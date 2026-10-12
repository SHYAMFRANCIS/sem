---
title: "UNIT V — Multivariate and Time Series Analysis"
unit: 5
subject: "Data Exploration and Visualization (DEV)"
source: "DEV Unit V MULTIVARIATE AND TIME SERIES ANALYSIS.pdf (28 pages)"
tags: [DEV, data-exploration, multivariate, time-series, unit-5, data-cleaning, ARIMA]
---

# Unit V — Multivariate and Time Series Analysis

**Unit scope (from the unit header, Unit V, p.1):** Introducing a Third Variable · Causal Explanations · Three-Variable Contingency Tables and Beyond · Longitudinal Data · Fundamentals of TSA · Characteristics of time series data · Data Cleaning · Time-based indexing · Visualizing · Grouping · Resampling.

Sections covered: **5.1** Introducing a Third Variable · **5.2** Causal Explanations · **5.3** Three-Variable Contingency Tables and Beyond · **5.4** Longitudinal Data · **5.5** Fundamentals of TSA and Characteristics of Time Series Data · **5.6** Data Cleaning (5.6.1 concept & methods, 5.6.2 time-based indexing / visualizing / grouping / resampling).

> [!info] Related units in this vault
> Smoothing and time-series *components* are treated in [[Unit-III-Univariate-Analysis]] — this note links there and does not repeat that material. Two-way contingency tables and the standard association measures are in [[Unit-IV-Bivariate-Analysis]] — §8 below deliberately does not reproduce them.

> [!warning] Read this note's honesty markers
> The 28-page source is an **exam summary**, not a textbook. Several syllabus-named topics appear only as a *name* or a *single sentence*. Every such place is flagged with a `> [!warning] Not sufficiently covered in the provided notes` callout. Do not attempt those derivations from memory in the exam — the notes will not support them.

---

## 1. Introduction & scope (Unit V, pp.1, 6)

### 1.1 What "multivariate" means here

The source opens with the syllabus-level framing (p.1):

> "The data analysis involving three variables is termed as three variable analyses or more precisely it is termed as multivariate analysis."
> "Multivariate analysis (MVA) is a statistical procedure for analysis of data involving more than one type of measurement or observation. It may also mean solving problems where more than one dependent variable is analyzed simultaneously with other variables."

The third clause above is the **correct** definition and is the one to write in the exam.

> [!bug] Source defect (p.1)
> The *first* sentence of the paragraph — "Multivariate analysis is defined as a process of involving multiple dependent variables resulting in one outcome" — is self-contradictory (multiple *dependent* variables producing *one* outcome) and contradicts the correct sentence immediately following it. This is almost certainly a drafting/typographic error. **Preserved here, but do not reproduce it as the definition.** Use the "more than one type of measurement or observation" version.

The rest of p.1 motivates the topic: "This explains that the majority of the problems in the real world are multivariate. For example, one cannot predict the weather of any year based on the season. There are multiple factors like pollution, humidity, precipitation and other related factor."

### 1.2 Why this unit matters

"Applications of multivariate analysis are found in almost all the disciplines which make up the bulk of policy-making, e.g. economics, healthcare, pharmaceutical industries, applied sciences, sociology and many more. Multivariate analysis has particularly enjoyed a traditional stronghold in the field of behavioural sciences like psychology, psychiatry and allied fields because of the complex nature of the discipline." (p.6)

---

## 2. Introducing a Third Variable (5.1, pp.1–5)

### 2.1 The basic vocabulary

In a statistical model there is "generally one way that a predictor X and a response Y can relate" (p.1):

```mermaid
flowchart LR
  X["Predictor X"] -->|"Statistical relationship - 1"| Y["Response Y"]
```

Key points from p.1:

| Point | Source wording / meaning |
|---|---|
| Form of the relationship | "This relationship can take on different forms, of course, like a line or a curve, but there is really only one relationship here to measure." |
| Purpose | "Usually the point is to model the predictive ability, the effect of X on Y." |
| Direction is a choice | "One could have switched the direction of the arrow to indicate that Y predicts X or used a two-headed arrow to show a correlation, with no direction, but that is a whole other story." |
| Convention in the text | "In current text Y is the response variable and X the predictor." |
| Adding a third variable | "A third variable another predictor can relate to X and Y in a number of different ways. How this predictor relates to X and Y changes the fact that how the relationship between X and Y is interpreted." |
| Naming caveat | "These relationships have common names, but the names sometimes differ across fields" |
| The two rules that matter more than the names | 1. "Make sure that relationships being tested will answer the analysis questions." 2. "The relationship reflects the data." |

**Terminology used throughout §2:**

- **Predictor (X)** — the variable doing the explaining/predicting.
- **Response (Y)** — the variable being explained; "there is a clear response variable, although not necessarily a causal relationship."
- **Third variable (Z)** — can be a *covariate*, a *confounder*, a *mediator* or a *moderator* depending on **how** it attaches to X and Y.

### 2.2 The five relationships — overview diagram

```mermaid
flowchart TD
  S["X --> Y  (a simple predictor-response pair)"]
  S --> R1["1. Covariate correlated with X<br/>Z correlated with X; both predict Y"]
  S --> R2["2. Covariate independent of X<br/>Z unrelated to X; effects do not overlap"]
  S --> R3["3. Spurious relationship<br/>Z confounds X and Y"]
  S --> R4["4. Mediation<br/>X --> Z --> Y causal pathway"]
  S --> R5["5. Moderation<br/>Z changes the effect of X on Y"]
```

### 2.3 Relationship 1 — Covariate correlated with X (pp.2–3)

> [!note] Source duplication (pp.2 and p.3)
> The notes present this same block of bullets **twice** — once under the "Statistical relationship – 2" figure and again under the heading "1. Covariate correlated with X". The second printing adds only the word *multicollinearity* (the first prints "multi co linearity"). They are consolidated here into one subsection. In an exam, answer it **once**.

**Source claim:** "In this model, the covariate, Z is correlated with X and both predict Y."

```mermaid
flowchart LR
  X["Predictor X"] -->|"X to Y is no longer the full effect"| Y["Response Y"]
  Z["Covariate Z"] -->|"joint effect on Y"| Y
  X --- Z
```

*(`X --- Z` = X and Z are **not independent**.)*

Consequences, in the source's own terms:

| # | Statement |
|---|---|
| 1 | "Because X and Z are not independent, there will usually be some joint effect on Y – some part of the relationship between X and Y that cannot be distinguished from the relationship between Z and Y." |
| 2 | "The relationship between X and Y is no longer the full effect of X on Y." |
| 3 | "It is the **marginal, unique effect** of X on Y, after controlling for the effect of Z." |
| 4 | "While the model fit as a whole will include both the joint and the unique effects of both X and Z on Y, the **regression coefficient for X will only include its unique effect**." |
| 5 | "When both X and Z are observed variables, this is nearly always the situation." |
| 6 | Collinearity limit: "As long as the correlation is moderate, it is still possible to measure the unique effect of X. If it gets too high, however, one will start to hit a point of **multicollinearity** in which the model has problems calculating estimates." |

**Worked example from the source (soil cores):**

> "A good example of this kind of relationship would be in a study that measures the nutritional composition of soil cores at different altitudes and moisture levels."
> "Because water flows downhill, lower altitudes (X) tend to be more moist (Z). So while one can't completely separate altitude from moisture levels, as long as they are only moderately correlated, one should be able to find the unique effect of altitude on **potassium** levels."

Mapping the example: $X$ = altitude, $Z$ = moisture level, $Y$ = potassium level.

**How to test it (source procedure):** "Test this effect by including X and Z in a model together. To understand how much Z and X overlap in their explanation of Y, **rerun the model without Z** and look at how much X's coefficient changes."

### 2.4 Relationship 2 — Covariate independent of X (pp.3–4)

**Source claim:** "When a covariate Z is **NOT** related to X, it has a slightly different effect. It needs to be able to predict Y as well to be useful in the model, but the effects of X and Z does not overlap."

```mermaid
flowchart LR
  X["Predictor X"] --> Y["Response Y"]
  Z["Covariate Z"] -->|"explains separate variance in Y"| Y
  X -.- Z
```

*(`X -.- Z` = no association between X and Z; note this is deliberately different from relationship 1.)*

| # | Statement |
|---|---|
| 1 | "Including Z in the model often leads to the relationship between X and Y becoming **more significant** because Z has explained some of the otherwise unexplained variance in Y." |
| 2 | Example: "An example of this kind of covariate is when an experimental manipulation (X) on response time (Y) only becomes significant when one can control for **finger dexterity** levels (Z)." |
| 3 | "If finger dexterity has a large effect on response time and one do not account for it, all of that variation due to dexterity will go into **unexplained error – the denominator of the test statistic**." |
| 4 | "Controlling for that variance means it is no longer unexplained and is removed from the denominator." |

Mapping the example: $X$ = experimental manipulation, $Y$ = response time, $Z$ = finger dexterity.

**How to test it (source procedure):** "Test this type of effect by running **hierarchical regression**. (add each predictor in a separate step)". The source has the garbled word "cache predictor" — read as **each predictor**.

### 2.5 Relationship 3 — Spurious relationship (p.4)

**Source claim:** "A **confounding** variable Z creates a spurious relationship between X and Y because Z is related to **both** X and Y."

```mermaid
flowchart LR
  X["Predictor X<br/>(ice-cream consumption)"] -->|"spurious relationship"| Y["Response Y<br/>(number of shark attacks)"]
  Z["Confounder Z<br/>(Temperature)"] --> X
  Z --> Y
```

*Both arrows into X and Y from Z are the distinguishing feature: a confounder points at both.*

| # | Statement |
|---|---|
| 1 | "This is the relationship seen in most 'correlation is not causation' examples: The amount of ice cream consumption (X) in a month predicts number of shark attacks (Y). Do sharks like eating ice-cream laden people? No." |
| 2 | "This spurious relationship is created by a confounder that leads to increases in both ice-cream consumption and shark attacks: **Temperature (Z)**. People both eat more ice-cream and swim in the ocean in hotter months." |
| 3 | "It can be difficult to distinguish between this relationship and #1 above through **testing alone**. This is a situation where one has to entertain spuriousness as a possibility and question the results." |

> [!tip] Exam discriminator
> **Relationship 1 vs Relationship 3 are statistically hard to tell apart** (the notes say so explicitly). Both have Z attached to X and Y; the difference is *interpretive* — in #1 Z is a legitimate covariate you control for, in #3 Z is a confounder that created an artefact. If asked to distinguish, the source's answer is: it cannot be done by testing alone, so one must entertain the possibility and question the results.

### 2.6 Relationship 4 — Mediation (p.4)

**Source claim:** "Mediation indicates a **specific causal pathway**. It occurs when at least part of the reason X affects Y is through Z. X affects Z and Z affects Y."

```mermaid
flowchart LR
  X["Predictor X<br/>(Stress)"] -->|"direct effect of X on Y"| Y["Response Y<br/>(Depression)"]
  X -->|"X affects Z"| Z["Mediator Z<br/>(stress hormones)"]
  Z -->|"Z affects Y"| Y
```

*Distinguishing pattern: a **chain**, X → Z → Y, plus a direct X → Y.*

| # | Statement |
|---|---|
| 1 | "There are then two effects of X on Y: The **indirect effect** of X on Y **through Z** and the **direct effect** of X on Y." |
| 2 | Example: "if the relationship between stress (X) and depression (Y) was mediated through increased levels of stress hormones (Z)." |
| 3 | Tests: "There are a number of ways to test for mediation, including running a **series of regression models** and through **path analysis**. More modern approaches recommend **testing the strength of the indirect effect**." |

### 2.7 Relationship 5 — Moderation (p.5)

**Source claim:** "Despite the similarity in the names, a moderation is an entirely different beast than mediation. Moderation indicates that **the effect of X on Y is different for different values of Z**. In other words, Z moderates (affects) the effect of X on Y."

```mermaid
flowchart LR
  X["Predictor X<br/>(Depression)"] -->|"effect differs by Z"| Y["Response Y<br/>(Physical health score)"]
  Z["Moderator Z<br/>(Poverty status Yes/No)"] -.->|"acts on the X to Y link"| X
```

*Distinguishing pattern: Z has **no arrow of its own into Y**; it acts on the **X → Y effect**. Mermaid cannot target an arrowhead, so Z is drawn pointing at the X end of the link — the caption above is the meaning.*

| # | Statement |
|---|---|
| 1 | "Maybe when Z is large, there is a strong positive relationship between X and Y but when Z is small, there is no relationship between X and Y." |
| 2 | "So essentially, it can be said that **X predicts Y in different ways, depending on the value of Z**." |
| 3 | "**X and Z can be correlated or not.**" (moderation does *not* require Z ⊥ X) |
| 4 | Example: "the relationship between depressions (X), physical health scores (Y) and poverty status (Z). Poverty status (Yes/No) would be said to moderate the relationship between depression and physical health if there was a **weak negative** relationship among people not in poverty but a **strong negative** relationship among people in poverty." |

**How to test it:** "Test moderation by including an **interaction term** between X and Z."

The source adds a closing general point (p.5): "All of these relationships can occur with more than two predictors in the model and a model can contain more than one of them. Figuring out the potential relationships among variables is often the fun part of data analysis."

### 2.8 Comparison of the five relationships

| | **1. Covariate correlated with X** | **2. Covariate independent of X** | **3. Spurious relationship** | **4. Mediation** | **5. Moderation** |
|---|---|---|---|---|---|
| **Role of Z** | Covariate | Covariate | **Confounder** | **Mediator** | **Moderator** |
| **Z → X link** | Present (correlated) | **Absent** | Present | Present ($X \to Z$) | May or may not exist |
| **Z → Y link** | Present | Present (independent of X's effect) | Present | Present ($Z \to Y$) | **No direct link**; changes the X→Y effect |
| **X → Y coefficient is** | The *marginal / unique* effect of X after controlling for Z | Becomes *more significant* as Z removes unexplained variance | Meaningless — artefact of Z | The *direct* effect (the other part travels through Z) | Effect that *varies with Z* |
| **Arithmetic (source)** | $Y = b_0 + b_1X + b_2Z + \varepsilon$ — unique + joint parts of X and Z appear in model fit | Test by **hierarchical regression** (add each predictor in a separate step) | — | Test by a **series of regressions** / path analysis; test strength of indirect effect | Test by an **interaction term** $X \times Z$ |
| **Source example** | Soil cores: altitude (X), moisture (Z), potassium (Y) | Experimental manipulation (X) → response time (Y), controlling finger dexterity (Z) | Ice-cream consumption (X) → shark attacks (Y), confounded by temperature (Z) | Stress (X) → depression (Y) via stress hormones (Z) | Depression (X) → physical health (Y), moderated by poverty status (Z) |
| **Watch out for** | Multicollinearity if $r_{XZ}$ gets too high | Z is useless unless it also predicts Y | Hard to distinguish from #1 by testing alone | "an entirely different beast" — no, that is moderation | Not restricted by $X \perp Z$ |

---

## 3. The objective of multivariate analysis — five central goals (p.6)

| # | Goal | Source statement |
|---|---|---|
| 1 | **Data reduction or structural simplification** | "This helps data to get simplified as possible without sacrificing valuable information. This will make interpretation easier." |
| 2 | **Sorting and grouping** | "When there are multiple variables, groups of 'similar' objects or variables are created, based upon measured characteristics." |
| 3 | **Investigation of dependence among variables** | "The nature of the relationships among variables is of interest. Are all the variables mutually independent or are one or more variables dependent on the others." |
| 4 | **Prediction relationships between variables** | "Must be determined for the purpose of predicting the values of one or more variables based on observations on the other variables." |
| 5 | **Hypothesis construction and testing** | "Specific statistical hypotheses, formulated in terms of the parameters of multivariate populations, are tested. This may be done to validate assumptions or to reinforce prior convictions." |

---

## 4. Multivariate analysis techniques (pp.6–10)

### 4.1 The classification

The source's classifier is a single question (p.6): **"Are the involved variables dependent on each other or not?"**

```mermaid
flowchart TD
  A["Multivariate analysis techniques"] --> B{"Are the involved variables<br/>dependent on each other?"}
  B -->|"Yes — one or some variables<br/>depend on others"| C["DEPENDENCE TECHNIQUES"]
  B -->|"No — variables can be neither<br/>dependent nor independent"| D["INTERDEPENDENCE TECHNIQUES"]
  C --> C1["1. Multiple regression"]
  C --> C2["2. Conjoint analysis"]
  C --> C3["3. Multiple discriminant analysis"]
  C --> C4["4. A linear probability model"]
  C --> C5["5. MANOVA"]
  C --> C6["6. Canonical correlation analysis"]
  C --> C7["7. Structural equation modeling"]
  D --> D1["1. Factor analysis"]
  D --> D2["2. Cluster analysis"]
  D --> D3["3. Multidimensional scaling"]
  D --> D4["4. Correspondence analysis"]
```

| | **Dependence techniques** | **Interdependence techniques** |
|---|---|---|
| Definition (p.6, p.9) | "Dependence methods are used when one or some of the variables are dependent on others." | "Interdependence techniques are a type of relationship that variables **cannot be classified as either dependent or independent**." |
| Question asked | "can the values of two or more independent variables be used to explain, describe or predict the value of another, dependent variable?" | "what is the **structure** of the dataset?" |
| Source summary (p.9) | "One is about the effect of certain variables on others" | "the other is all about the **structure of the dataset**." |
| Purpose (p.9) | Cause-and-effect | "to understand the structural makeup and underlying patterns within a dataset" |
| Machine-learning framing (p.6) | "used to build predictive models… The analyst enters input data into the model, specifying which variables are independent and which ones are dependent" | — (none given) |
| Techniques | Multiple regression; Conjoint; Multiple discriminant analysis; Linear probability model; MANOVA; Canonical correlation; Structural equation modeling | Factor analysis; Cluster analysis; Multidimensional scaling; Correspondence analysis |

Simple example of a dependence setup given by the source (p.6): "the dependent variable of 'weight' might be predicted by independent variables such as 'height' and 'age'."

### 4.2 Dependence techniques — detail

#### 4.2.1 Multiple regression (p.7)

"Multiple regression is an extension of simple linear regression. It is used when one wants to predict the value of a variable based on the value of **two or more** other variables."

Vocabulary the source insists on: the predicted variable is "the dependent variable (or sometimes, the **outcome, target or criterion** variable)". The model uses multiple $x$ variables — the notes print the data-vector layout as `(x1)1, (x2)1, (x3)1, Yl)`, i.e. several $x$ columns and one $y$ column.

> [!warning] Not sufficiently covered in the provided notes
> "Multiple regression is an extension of simple linear regression" — that is the whole treatment. The notes give **no multiple-regression equation, no coefficient-estimation method, no $R^2$/Adjusted $R^2$, no $F$-test, no assumption checks, and no worked example**. (The general linear model is assumed to be covered in earlier units.)

#### 4.2.2 Conjoint analysis (p.7)

- A "survey-based statistical technique used in market research that helps determine **how people value different attributes** (feature, function, benefits) that make up an individual product or service."
- Objective: "to determine the choice decisions of the end-user, which drives the policy/product/service."
- Fields: "marketing, product management, operations research, etc."

> [!warning] Not sufficiently covered in the provided notes
> "'Conjoint analysis' is a survey-based statistical technique used in market research" — four sentences in total. **No conjoint design (full/fractional), no part-worth or utility model, no profile/attribute-level notation, no estimation procedure, no worked example.**

#### 4.2.3 Multiple discriminant analysis (p.7)

**Objective:** "to determine **group membership** of samples from a group of predictors by finding linear combinations of the variables which **maximize the differences** between the variables being studied, to establish a model to sort objects into their appropriate populations with minimal error."

**The discriminant equation** (p.7, reproduced in LaTeX):

$$
F \;=\; B_0 \;+\; B_1X_1 \;+\; B_2X_2 \;+\; \cdots \;+\; B_pX_p \;+\; \varepsilon
$$

| Symbol | Meaning, per the source |
|---|---|
| $F$ | "a **latent variable** formed by the linear combination of the dependent variable" |
| $X_1, X_2, \ldots, X_p$ | "X1, X2 … Xp is the $p$ independent variable" |
| $\varepsilon$ | "is the **error term**" |
| $B_0, B_1, B_2, \ldots, B_p$ | "are the **discriminant coefficients**" |

> [!warning] Not sufficiently covered in the provided notes
> "The objective of discriminant analysis is to determine group membership of samples" — the notes give the **equation only**. There is **no derivation, no worked numerical example, no explanation of how $F$ is converted into a group assignment, no discriminant-function sign/parity rule, no classification-accuracy measure, and no interpretation guidance.**

#### 4.2.4 A linear probability model (LPM) (p.7)

**Definition:** "a regression model where the outcome variable is **binary** and one or more explanatory variables are used to predict the outcome. Explanatory variables can themselves be binary or be continuous."

- Applicability rule (p.7): "If the classification involves a binary dependent variable and the independent variables include **non-metric** ones, it is better to apply linear probability models."
- Binary outcomes are everywhere: "Whether a person died or not, broke a hip, has hypertension or diabetes, etc."
- "One typically wants to understand what the **probability** of the binary outcome is given explanatory variables."
- Why the linear model works (p.7): "If Y is an indicator or dummy variable, then $E[Y \mid X]$ is the proportion of 1s given X, which is interpreted as a probability of Y given X."

**The model** (p.7, reproduced in LaTeX):

$$
\mathrm{Died}_i \;=\; B_0 \;+\; B_1\,\mathrm{age}_i \;+\; \varepsilon_i
$$

**Interpretation (p.7):** "One can then interpret the parameters as the **change in the probability of Y when X changes by one unit** or for a small change in X. For example, if one models [death], one could interpret $\hat{\beta}_1$ as the change in the probability of death for an additional year of age."

| Symbol | Meaning |
|---|---|
| $\mathrm{Died}_i$ | binary (indicator/dummy) outcome for person $i$ — 1 = died, 0 = did not |
| $\mathrm{age}_i$ | explanatory variable for person $i$ |
| $B_0$ | intercept (baseline probability) |
| $B_1$ (estimated as $\hat\beta_1$) | change in $P(\mathrm{Died}=1)$ per additional year of age |
| $\varepsilon_i$ | error term |

> [!warning] Not sufficiently covered in the provided notes
> "A Linear Probability Model (LPM) is a regression model where the outcome variable is binary" — the notes give the model and one-sentence interpretation. **No discussion of the two LPM problems the method is famous for (predicted probabilities outside [0,1]; heteroskedastic errors), no remedy (logit/probit), no goodness-of-fit measure, no worked numbers.**

#### 4.2.5 MANOVA (p.8)

- "MANOVA is an extension of a common analysis of variance (ANOVA)." In ANOVA, "differences among various group means on a **single**-response variable are studied."
- "MANOVA is used to measure the effect of **multiple independent variables** on **two or more dependent variables**."
- Design constraints the source flags: "the **independent variables are categorical**, while the **dependent variables are metric** in nature."
- What it does: "one is looking at various combinations of the independent variables to compare how they differ in their effects on the dependent variable."
- Hypothesis: "The hypothesis concerns a comparison of **vectors of group means**."
- "A MANOVA has one or more factors (each with two or more levels) and two or more dependent variables. The calculations are extensions of the **general linear model** approach used for ANOVA."
- Side note the source makes: "ANOVA remains one of the most widely used statistical models in academia."

> [!warning] Not sufficiently covered in the provided notes
> "MANOVA is used to measure the effect of multiple independent variables on two or more dependent variables" — that is the extent of it. **No multivariate test statistics are given** (no Wilks' lambda, Pillai's trace, Hotelling's $T^2$, Roy's largest root), **no null hypothesis written symbolically, no df formulas, no post-hoc comparisons, no assumptions, no worked example.** If the syllabus asks for MANOVA test statistics, these notes cannot answer it.

#### 4.2.6 Canonical correlation analysis (p.9)

- "the study of the **linear relations between two sets of variables**. It is the multivariate extension of correlation analysis."
- Two typical purposes: **data reduction** and **data interpretation**.
- Motivation for reduction: "One can compute all correlations between variables from the one set ($p$) to the variables in the second set ($q$) [the source prints the second set size as a missing symbol — see note], however **interpretation is difficult when $pq$ is large**."
- "Canonical correlation analysis allows us to **summarize the relationships into a lesser number of statistics while preserving the main facets** of the relationships. In a way, the motivation for canonical correlation is very similar to **principal component analysis**."

> [!bug] Source glyph loss (p.9)
> "…from the one set (p) to the variables in the second set (), however interpretation is difficult when pq is large." The size of the second variable set was lost in PDF extraction; it is plainly $q$ (hence "$pq$ is large"). The earlier "typical purposes" list on p.9 also lists only two items, so no other set size is recoverable from the text.

> [!warning] Not sufficiently covered in the provided notes
> "Canonical correlation analysis is the study of the linear relations between two sets of variables" — a definition plus **two bullet points of uses**. **No canonical correlation equation, no canonical variate extraction, no significance test, no procedure, no example.**

#### 4.2.7 Structural equation modeling (p.9)

> "Structural equation modeling is a multivariate statistical analysis technique that is used to analyze structural relationships. It is an extremely broad and flexible framework for data analysis, perhaps better thought of, as a **family of related methods** rather than as a single technique."

That is the complete treatment — three sentences.

> [!warning] Not sufficiently covered in the provided notes
> "Structural equation modeling is a multivariate statistical analysis technique that is used to analyze structural relationships" — **three sentences, full stop**. No path diagram, no measurement/structural model distinction, no latent-variable notation, no identification conditions, no estimation method, no fit indices (CFI/RMSEA), no example.

### 4.3 Interdependence techniques — detail

#### 4.3.1 Factor analysis (p.9)

- "a way to **condense** the data in many variables into just a few variables. For this reason, it is also sometimes called '**dimension reduction**'."
- "It makes the grouping of variables with high correlation."
- "Factor analysis includes techniques such as **principal component analysis** and **common factor analysis**."

> [!warning] Not sufficiently covered in the provided notes
> "Factor analysis is a way to condense the data in many variables into just a few variables" — **three sentences**. No factor model equation, no extraction methods (eigenvalue, scree), no rotation, no number-of-factors rule, no loadings/communalities, no KMO/Bartlett, no example. [[Unit-IV-Bivariate-Analysis]] may carry the correlation/prerequisite material, but the extraction content is absent here.

#### 4.3.2 Cluster analysis (p.9)

- "a class of techniques that are used to **classify objects or cases into relative groups called clusters**."
- "there is **no prior information** about the group or cluster membership for any of the objects."
- Advantage: "adaptable to changes and helps single out useful features that distinguish different groups."

> [!warning] Not sufficiently covered in the provided notes
> "Cluster analysis is a class of techniques that are used to classify objects or cases" — **three sentences**. No distance measure, no linkage method (single/complete/average/Ward), no hierarchical vs k-means distinction, no dendrogram interpretation, no cluster-validation measure.

#### 4.3.3 Multidimensional scaling (MDS) (pp.9–10)

- "a technique that creates a **map displaying the relative positions of several objects, given only a table of the distances between them**."
- "The map may consist of **one, two, three or even more dimensions**."
- "The program calculates either the **metric** or the **non-metric** solution."
- "The table of distances is known as the **proximity matrix**. It arises either directly from experiments or indirectly as a **correlation matrix**."

> [!warning] Not sufficiently covered in the provided notes
> "…given only a table of the distances between them" — the definition is complete but there is **no classical (metric) scaling formula, no stress/kruskal non-metric objective, no eigendecomposition of the double-centred proximity matrix, no goodness-of-fit measure, no worked map.**

#### 4.3.4 Correspondence analysis (p.10)

- "a method for **visualizing the rows and columns of a table of non-negative data as points in a map**, with a specific spatial interpretation."
- "Data are usually counted in a **cross-tabulation**, although the method has been extended to many other types of data using appropriate data transformations."

> [!warning] Not sufficiently covered in the provided notes
> "Correspondence analysis is a method for visualizing the rows and columns of a table of non-negative data" — **two sentences**. No inertia/$\chi^2$ distance formula, no SVD of the correspondence matrix, no percentage-of-inertia explanation, no row/column interpretation rules, no example.

---

## 5. Interpretation of results (p.10)

> "Interpretation of results is probably the **most difficult part** in the technique. The relevant results are generally summarized in a table with an associated text."

| What must be highlighted | Source wording |
|---|---|
| Multivariate test statistics | "Multivariate test statistics used" |
| Degrees of freedom | "Degrees of freedom" |
| Appropriate test statistic | "Appropriate test statistics used" |
| Calculated p-value | "Calculated p-value (p < x)" — the source prints "(p < x)"; the symbol denoting the comparison point was lost in extraction; read as "p < α" |

And the decisive sentence (p.10):

> "**Reliability and validity of the test are the most important determining factors in such techniques.**"

> [!warning] Not sufficiently covered in the provided notes
> "Reliability and validity of the test are the most important determining factors" — one sentence. **No definition of reliability or validity, no coefficient (Cronbach's α, KMO, etc.), no threshold, no discussion of internal vs external validity.** Do not assume earlier-unit content here.

---

## 6. Parametric vs Non-parametric tests (p.11)

"One of its most distinguishing features is that it can be used in parametric as well as non-parametric tests."

- **Parametric tests:** "Tests which make certain assumptions regarding the distribution of data, that is, within a **fixed parameter**."
- **Non-parametric tests:** "Tests which do not make assumptions with respect to distribution. On the contrary, the distribution of data is assumed to be **free of distribution**."

The source's 5-row comparison table, reproduced verbatim:

| S.No | Parametric tests | Non-parametric tests |
|---|---|---|
| 1 | Based on interval / ratio scale. | Based on nominal / ordinal scale. |
| 2 | Outliers absent. | Outliers present. |
| 3 | Uniformly distributed data. | Nonuniform data. |
| 4 | Equal variance. | Unequal variance. |
| 5 | Sample size is usually large. | Small sample size. |

> [!note] Cross-reference
> *Outliers* are the pivot of rows 2 and 4 — see §7 of this note (Data Cleaning) for why the outlier treatment determines which branch you can use. Note also that the source lists **no named test** (no t-test, Mann–Whitney, chi-square…) in this table — it is a comparison of *assumptions* only.

---

## 7. Causal explanations (5.2, pp.11–12)

### 7.1 Science as a deterministic approach

> "Science is a **deterministic approach** that searches for causal relationships (explanations) as it seeks to discover whether X causes Y or whether the independent variable causes changes in the dependent variable."

But causal claims are hedged (p.11):

| # | Statement |
|---|---|
| 1 | "Causal explanations are usually expressed in terms of **probability**." |
| 2 | "Historians can never assert that an effect will always happen but only that it will **probably** happen. Historians therefore seldom use the term 'cause' but instead employ terms like '**influence**', '**may cause**' etc." |
| 3 | "Causal explanations use **equivocal terms** to express the degree of uncertainty embedded in their causal explanation." |
| 4 | "Logically demonstrating that the occurrence of an event caused a later event to happen is a process **fraught with all kinds of dangers**." |
| 5 | "The biggest danger revolves around the issue of **connections**. Just because Event A occurred **before** Event B, it does not necessarily follow that A caused B to occur." |

### 7.2 The three conditions for establishing a causal relationship (p.11)

| # | Condition | Source statement |
|---|---|---|
| 1 | **Correlation** | "There must be a correlation between the two events. A correlation is the degree to which the occurrence of one event is associated with the occurrence of another event. It is the degree of **interactivity** between two or more events." |
| 2 | **Proper temporal relationship** | "There must be a proper temporal relationship in the occurrence of events. **The cause must occur before the effect.**" |
| 3 | **Theoretical generalization** | "There must be some sort of theoretical generalization to connect the two events. Theoretical generalizations are almost always **implicit rather than explicit** in causal explanations. But they are nonetheless an **essential part of every logically valid causal explanation**." |

### 7.3 The seven logical pitfalls (pp.11–12)

> [!bug] Source numbering / Latin typo preserved (p.11)
> Items **1 and 2 both** use the Latin phrase *cum hoc, propter hoc* / *pro hoc, propter hoc*. Standard usage gives **post hoc, propter hoc** for the "effect before the cause" fallacy in item 2, and *cum hoc, propter hoc* ("with this, therefore because of this") is already correct for item 1. So item 2's "pro hoc" is most likely a typo for "post hoc". **Both are reproduced below exactly as printed**, with the flag attached — do not silently correct.

| # | Pitfall | Source statement |
|---|---|---|
| 1 | **Mistaking correlation for cause** (*cum hoc, propter hoc*) | "Correlation by itself can never establish cause. It **can disestablish a cause** but a correlation can occur without a cause. Correlation is only a **necessary** component of a causal explanation. It is **not sufficient** in itself to explain cause." |
| 2 | **Putting effect before the cause** (*pro hoc, propter hoc* — probable typo for *post hoc*) | "The effect must always follow the cause and it must be separated by an **interval of time** (even if it is very short). **Cause and effect cannot happen at exactly the same time.**" |
| 3 | **Reductionism** | "It happens when a historian **reduces complexity or diversity to uniformity** in a causal explanation. Most common form is the **confusion of a probable or possible cause with the prime cause**." |
| 4 | **Indiscriminate pluralism** | "Occurs when a number of causal factors are put forward to explain an event but they are **neither carefully defined nor weighted**. Just thrown at the reader and the result is hopeless confusion." |
| 5 | **The fallacy of identity** | "There should not be the assumption that **a cause must resemble its effect**." |
| 6 | **The fallacy of responsibility as a cause** | "merges two different questions and demands a single answer. '**why did it happen?**' with '**who is to blame?**'. For example the historians must always be careful not to allow their **moral inclination to blame** someone for an event to confuse their empirical attempt to identify the cause of the event." |
| 7 | **Fallacy of mechanistic cause** | "breaks down the components of a causal complex (i.e., isolate the various causes for an event) and **analyze them independently from each other**. Problem with this is that, most of time, various causes **interact** with each other to produce an event. Independently, they might not be that important but when they interact with other factors their importance becomes manifest." |

### 7.4 Examples of social causal claims (p.12)

- Population increase causes technological innovation.
- A free press causes a low incidence of famine.
- Transport systems cause patterns of commerce and habitation.
- New market conditions cause changes in systems of norms.

> [!note] How to use these in an answer
> Each bullet is a *claim* of the form "A causes B" that satisfies only some of §7.2. Test each against the three conditions: is there a demonstrated correlation? is the temporal order established? is there an explicit theoretical generalization linking them? These are the sentences to apply the pitfalls to.

---

## 8. Three-variable contingency tables and beyond (5.3, p.12)

### 8.1 The setup

- "Three-way contingency tables involve **three binary or categorical variables**."
- "A three-way contingency table is a **cross-classification** of observations by the levels of three categorical variables."
- Suppose (p.12):
  - $X$ takes possible values $1, 2, \ldots, I$
  - $Y$ takes possible values $1, 2, \ldots, J$
  - $Z$ takes possible values $1, 2, \ldots, K$
- "If a triplet $(X, Y, Z)$ is collected for each individual in a sample of size $n$ then the data can be summarized as a **three-dimensional table**."
- Contrast supplied by the source: "The two variable or also termed as two-way contingency tables are tables having $I$ rows and $J$ columns, forming a $I \times J$ matrix."

### 8.2 Marginals

> "There are two general types of **marginal counts (or proportions)**, with **three specific marginal's for each type**."

The source names the two general types but does not name them (they are the conventional "for each level of a variable" and "over all levels" margins) — see the callout below.

### 8.3 Partial tables — the three ways (p.12)

> "To display three-way tables, we typically use a set of **two-way tables**. These are referred to as **partial tables**. There are **three ways** to do this:
> • Consider $I$, **Y × Z** tables for each level of **X**.
> • Consider $J$, **X × Z** tables for each level of **Y**.
> • Consider $K$, **X × Y** tables for each level of **Z**."

```mermaid
flowchart TD
  T["Three-way table<br/>X (1..I) x Y (1..J) x Z (1..K)<br/>one count per triplet, sample size n"]
  T --> A["VIEW 1<br/>I tables of Y x Z<br/>one per level of X"]
  T --> B["VIEW 2<br/>J tables of X x Z<br/>one per level of Y"]
  T --> C["VIEW 3<br/>K tables of X x Y<br/>one per level of Z"]
  C --> C1["e.g. X x Y within Z1"]
  C --> C2["e.g. X x Y within Z2"]
```

The source illustrates view 3: "There are two 2 × 2 tables above that make up the three-way table an X × Y table within $Z_1$ and an X × Y table within $Z_2$. These are known as partial tables."

> [!warning] Not sufficiently covered in the provided notes
> "Three-way contingency tables involve three binary or categorical variables" — the notes define $X(1..I)$, $Y(1..J)$, $Z(1..K)$ and list the three partial-table views, but **there is not a single three-way table with any numbers anywhere in the 28 pages**: no cell counts, no worked $2\times2\times2$, no conditional distributions, no test of conditional independence, and the two types of marginal counts are referred to but never named. **Any numeric example in the exam must be constructed from scratch** — the notes supply only the *structure*.
>
> *Related, deliberately not duplicated here:* two-way tables and their association measures belong to [[Unit-IV-Bivariate-Analysis]]. Partial tables are simply two-way tables *conditioned on* a third variable.

---

## 9. Longitudinal data (5.4, pp.13–14)

### 9.1 Definition (p.13)

> "A dataset is **longitudinal** if it tracks the **same type of information on the same subjects at multiple points in time**. For example, a longitudinal study refers to an investigation where participant outcomes and possibly treatments or exposures are collected at **multiple follow-up times**."
> "For example, part of a longitudinal dataset could contain specific students and their standardized test scores in **six successive years**."

### 9.2 The worked example — student scores 2001–2006 (p.13)

> [!bug] Source column-header glitch (p.13)
> The printed header is `Grade1 | Grade2 | Grade | Grade4 | Grade5 | Grade6` — the third column reads "**Grade**" instead of "**Grade3**", and the data below it is the 2003 score. Repaired to **Grade3** here. All data values are reproduced exactly as printed.

| Student Name | Grade1 (2001) Raw Score | Grade2 (2002) Raw Score | **Grade3 (2003) Raw Score** | Grade4 (2004) Raw Score | Grade5 (2005) Raw Score | Grade6 (2006) Raw Score |
|---|---|---|---|---|---|---|
| Ravi | 339 | 350 | 362 | 366 | 381 | 390 |
| Rani | 332 | 343 | 350 | 351 | 351 | 355 |
| Logu | 360 | 380 | 400 | 420 | 430 | 438 |

```mermaid
flowchart LR
  subgraph Rows
    R1["Ravi"]
    R2["Rani"]
    R3["Logu"]
  end
  subgraph Columns["Six successive measurement times"]
    Y1["Grade1 - 2001"]
    Y2["Grade2 - 2002"]
    Y3["Grade3 - 2003"]
    Y4["Grade4 - 2004"]
    Y5["Grade5 - 2005"]
    Y6["Grade6 - 2006"]
  end
  R1 --> Y1
  R1 --> Y6
  R2 --> Y1
  R2 --> Y6
  R3 --> Y1
  R3 --> Y6
```

*One value per subject per occasion; the "same subjects × repeated measures" shape is what makes it longitudinal.*

### 9.3 Why longitudinal data are valuable (pp.13–14)

> "The primary advantage of longitudinal databases is that they can **measure change**."

- **Teacher effectiveness (p.13):** "One can also estimate the overall **effectiveness of individual teachers** by examining the performance of successive classes of students they teach, as well as examine the extent to which teacher effectiveness **changes with experience or the composition of their classes**."
- **Policy evaluation (p.14):** "The longitudinal data extend into the past as well as the present. So one can evaluate the effect of a **specific policy** by looking at, say, student performance or teacher turnover **before as well as after** the policy was introduced. Longitudinal data also allow us to use sophisticated analytic strategies to measure the impact of various policies with **reasonable precision**."

### 9.4 The three benefits of longitudinal studies (p.14)

| # | Benefit | Source statement |
|---|---|---|
| 1 | **Incident events are recorded** | "A prospective longitudinal study measures the **new occurrence of event**. The timing of event onset can be correlated with recent changes in other factor impacting the event." |
| 2 | **Prospective ascertainment of exposure / impact factors** | "in a prospective study participants can have their **exposure status recorded at multiple follow-up visits**. This can alleviate **recall bias** where subjects who subsequently experience disease are more likely to recall their exposure (a form of measurement error)." |
| 3 | **Measurement of individual change in outcomes** | "A key strength of a longitudinal study is the ability to measure change in outcomes and/or exposure **at the individual level**. Longitudinal studies provide the opportunity to **observe individual patterns of change**." |

---

## 10. Fundamentals of TSA and characteristics of time series data (5.5, pp.14–16)

### 10.1 Definitions (p.14)

| Term | Source definition |
|---|---|
| **Time series** | "A collection of observations of well-defined data items obtained through **repeated measurements over time**. For example, measuring the value of retail sales each month of the year would comprise a time series." |
| **Time series data** | "data that is collected at different points in time. This is opposed to **cross-sectional data** which observes individuals, companies, etc. at a single point in time." |
| **Time series forecasting** | "the use of statistical methods to **predict future behavior based on historical data**." |
| **A time series (restated, p.15)** | "a **sequence of data points recorded through time**." |

**Applications listed (pp.14–15):** weather data · rainfall measurements · temperature readings · heart rate monitoring (EKG) · brain monitoring (EEG) · quarterly sales · stock prices · automated stock trading · industry forecasts · interest rates.

### 10.2 Decomposition into components

> "An observed time series can be decomposed into **three components**: The **trend** (long term direction), the **seasonal** (systematic, calendar related movements) and the **irregular** (unsystematic, short term fluctuations)." (p.14)

```mermaid
flowchart TD
  O["OBSERVED SERIES"] --> T["TREND<br/>long-term direction"]
  O --> S["SEASONAL<br/>systematic, calendar-related"]
  O --> I["IRREGULAR<br/>unsystematic, short-term"]
  O --> CY["CYCLE<br/>rises and falls, non-fixed magnitude,<br/>last longer than a calendar year"]
```

> [!note] Three vs four components
> The *definition* on p.14 names **three** components (Trend, Seasonal, Irregular). The "Time series patterns" subsection on pp.16–17 discusses **Cycle** as a fourth pattern. The diagram above shows all four and marks the Cycle as added at the patterns level. → [[Unit-III-Univariate-Analysis]] develops the decomposition/smoothing in full.

### 10.3 Important characteristics to consider first (p.15)

"Some important questions to first consider when first looking at a time series are:"

| # | Question (source wording, condensed) | Meaning |
|---|---|---|
| 1 | "Is there a **trend**, meaning that, on average, the measurements tend to increase (or decrease) over time?" | direction |
| 2 | "Is there **seasonality**, meaning that there is a regularly repeating pattern of highs and lows related to calendar time such as seasons, quarters, months, days of the week?" | periodicity |
| 3 | "Are there **outliers**? In regression, outliers are far away from the line. **With time series data, outliers are far away from other data.**" | anomalies |
| 4 | "Is there a **long-run cycle or period** unrelated to seasonality factors?" | business cycle |
| 5 | "Is there **constant variance** over time or is the variance non-constant?" | homoscedasticity |
| 6 | "Are there any **abrupt changes** to either the **level** of the series or the variance?" | structural breaks |
| 7 | "Time series can be classified into two different types: **Stock and flow**." | see §10.4 |

### 10.4 Stock versus flow (p.15)

> "A **stock** series is a measure of certain attributes **at a point in time** and can be thought of as '**stocktakes**'. For example, the **monthly labour force survey** is a stock measure because it takes stock of whether a person was employed in the reference week."

| Aspect | Stock (defined) | Flow |
|---|---|---|
| Concept | "a measure of certain attributes **at a point in time**"; "stocktakes" | *not defined in the notes* |
| Source example | Monthly labour force survey — "whether a person was employed in the **reference week**" | — |

> [!warning] Not sufficiently covered in the provided notes
> "Time series data can also be regular or irregular" and "A **stock** series is a measure of certain attributes at a point in time" — the notes define **stock only**. The term **flow** appears in the phrase "classified into two different types: Stock and flow" and is **never defined, never exemplified, and never contrasted with stock**. If the exam asks for both, the source supports only one half.

### 10.5 Order matters (p.15)

> "Thus, when dealing with time series data, **order matters**. Specifically, values in a time series express a **dependency on time**. Consequently, if one changes the order of a time series, one may change the meaning of the data."

### 10.6 Two important properties (p.15)

| # | Property (source wording) |
|---|---|
| 1 | "Data is measured **sequentially**." |
| 2 | "Each time unit has at most **one** data measurement." |

### 10.7 Regular versus irregular (p.15)

> "Time series data can also be regular or irregular. For **regular** time series, the measurements are **equally spaced in time**. For instance, this typically happens in **IoT applications**, where sensors and networks might fail and **missing data is expected to some degree**."

> [!bug] Source mismatch (p.15)
> The IoT / failing-sensor / missing-data sentence describes **irregularly spaced** observations, yet it is attached in the source to the sentence defining **regular** series. Flagged rather than silently re-assigned. As printed: the *definition* of regular is clear ("equally spaced in time"), but its *example* is inconsistent with it.

### 10.8 The two goals of forecasting (p.15)

> "First, to **identify patterns** that explain the behavior of the time series. Second, to **use these patterns to forecast (predict) new values**."

```mermaid
flowchart LR
  D["Historical data"] --> P["1. Identify patterns<br/>trend / seasonal / irregular / cycle"]
  P --> M["Fit a model"]
  M --> F["2. Use the patterns to forecast<br/>new values"]
  F --> U["Update as new data arrive"]
  U -.-> D
```

---

## 11. Simple forecast methods (p.16)

> "Time series forecasting has a rich family of algorithms. Some of the most basic ones include: • Average method • Moving average method • Naive method. These algorithms are **simple to understand**. Each takes a **different assumption** to predict new values."

| Method | Source assumption | Mechanical statement |
|---|---|---|
| **Average** | "assumes that a future event is best described by the **average of all past events**" | $\hat{Y}_{t+1} = \frac{1}{t}\sum_{i=1}^{t} Y_i$ |
| **Moving average** | "builds on simple average methods. Instead of using the average of **all** past events, it predicts a new event as the average over a **predefined number of recent values**." | $\hat{Y}_{t+1} = \frac{1}{k}\sum_{i=t-k+1}^{t} Y_i$ |
| **Naive** | "assumes that the **next event will be equal to the most recent one**" | $\hat{Y}_{t+1} = Y_t$ |

*The displayed formulas are the minimal algebraisation of the three sentences; the notes themselves give no symbols.*

> [!warning] Not sufficiently covered in the provided notes
> "The average method assumes that a future event is best described by the average of all past events" — the notes give **no formula, no worked series, no choice of the window $k$, no error metric (no MAD/MSE/MAPE), no accuracy comparison, and no limitations** of any of the three methods.

### 11.1 ILLUSTRATIVE pandas run — the three simple methods

> [!note] Illustrative, not from the notes
> The snippet below is **not in the source document**. It exists only to make §11 and §10.7 (resampling) concrete. It was actually executed; the printed output is real.

```python
import pandas as pd

# A made-up 24-month series (NOT from the notes)
idx = pd.date_range("2023-01-31", periods=24, freq="ME")
ts  = pd.Series([100, 92, 96, 101, 104, 110, 108, 103, 99, 95, 101, 118,
                 104, 97, 101, 106, 109, 115, 112, 107, 103, 99, 106, 126],
                index=idx, name="Activity")

k = 3
print("average method       :", round(ts.mean(), 2))
print("moving average (k=3) :", round(ts.tail(k).mean(), 2))
print("naive method         :", ts.iloc[-1])
```

**Actual output produced (pandas 3.0.6):**

```
average method       : 104.67
moving average (k=3) : 110.33
naive method         : 126
```

The three numbers differ only because each imposes a different assumption — which is exactly the source's point that "each takes a different assumption to predict new values."

---

## 12. Time series patterns (pp.16–17)

### 12.1 Trend (p.16)

> "The trend describes the **general behavior** of a time series. If a time series manifests **positive long-term slope** over time, it has an **upward trend**. If instead, it describes a general negative slope, it has a **downtrend**."

### 12.2 Seasonal effects and seasonal adjustment (p.16)

> "A **seasonal pattern** is any kind of fluctuation (change) in a time series that is caused by **calendar-related events**."
> "These events can be the **time of year** (like winter or summer) or the **time of day** or the **time of week**. **Seasonality always has fixed frequencies.** That is, a seasonal pattern always starts and ends in the same period of a week, year, etc."
> "A **seasonal effect** is a **systematic and calendar-related effect**."

| Seasonal effect named | Source example |
|---|---|
| Retail escalation | "the **sharp escalation in most retail series** which occurs around December in response to the Christmas period" |
| Weather-driven demand | "an **increase in water consumption in summer** due to warmer weather" |
| **Trading day effects** | "the number of working or trading days in a given month **differs from year to year** which will impact upon the level of activity in that month" |
| **Moving holiday effects** | "the **timing of holidays such as Easter varies**, so the effects of the holiday will be experienced in different periods each year" |

> [!note] "Seasonal adjustment" is named in the heading only
> The source heading reads "Seasonal effects and **seasonal adjustment**", but the body only defines seasonal *patterns/effects*. **No adjustment procedure, no moving-average-based seasonal index, no multiplicative model $Y = T \times S \times I$, no deseasonalising step is given.** → [[Unit-III-Univariate-Analysis]].

### 12.3 Cycle (p.17)

> "A **cyclical** pattern in a time series is a kind of change that is **not related to seasonal factors**. These are **rises and falls with non-fixed magnitudes** that can **last for more than a calendar year**. Cyclical patterns are **not repetitive**. Usually, they result from **external factors** which make them much harder to predict."
> "Forecasting methods usually take advantage of these patterns to produce reliable predictions."

### 12.4 Seasonality — sources of the seasonal component (p.17)

> "The seasonal component consists of effects that are **reasonably stable with respect to timing, direction and magnitude**. It arises from systematic, calendar related influences such as:"

| Source of the seasonal component | Source example |
|---|---|
| **Natural conditions** | "Weather fluctuations that are representative of the season (**uncharacteristic weather patterns such as snow in summer would be considered irregular** influences)" |
| **Business and administrative procedures** | "Start and end of the **school term**" |
| **Social and cultural behaviour** | "**Christmas**" |
| **Moving holiday effects** | "Holidays which occur each year, but whose **exact timing shifts** — Easter, Chinese New Year." |

The moving-holiday effect is separated out because it is calendar-related and systematic but "**not stable in their annual timing** or are caused by **variations in the calendar from year to year**".

### 12.5 Irregular component (p.17)

> "The irregular component (sometimes also known as the **residual**) is what remains after the **seasonal and trend** components of a time series have been estimated and removed."

---

## 13. Time series graph, mean reverting data, structural breaks (p.17)

### 13.1 The time series graph

> "A time series graph plots **observed values on the y-axis** against an **increment of time on the X-axis**. These graphs visually highlight the behavior and patterns of the data and **can lay the foundation for building a reliable model**."

Visualising time series data gives "a **preliminary tool** for detecting if data":

| # | Detectable feature |
|---|---|
| 1 | "Is **mean-reverting** or has **explosive** behavior." |
| 2 | "Has a **time trend**." |
| 3 | "Exhibits **seasonality**." |
| 4 | "Demonstrates **structural breaks**." |

"This, in turn, can help **guide the testing, diagnostics and estimation methods** used during time series modeling and analysis."

### 13.2 Mean reverting data (p.17)

> "Mean reverting data **returns**, over time, to a **time-invariant mean**. It is important to know whether a model includes a **non-zero mean** because it is a **prerequisite** for determining appropriate testing and modeling methods."
> "For example, **unit root tests use different regressions, statistics and distributions when a non-zero constant is included** in the model."

> [!bug] Typo (p.17) — "rectums" is printed for "returns".

### 13.3 Structural breaks (p.17)

> "Sometimes time series data shows a **sudden change in behavior at a certain point in time**."
> "These structural breaks can create **instability in the parameters** of a model. This, in turn, can **diminish the validity and reliability** of that model."
> "Though statistical methods and tests should be used to test for structural breaks, **time series plots can help for preliminary identification**."
> "Structural breaks in the **mean** of a time series will appear in graphs as **sudden shifts in the level of the data at certain breakpoints**."

> [!warning] Not sufficiently covered in the provided notes
> "Sometimes time series data shows a sudden change in behavior at a certain point in time" — the **concept and its consequence** are given, but **no break test** is named or described (no Chow test, no Quandt–Andrews/breakpoint test, no Bai–Perron, no CUSUM). The notes only say "statistical methods and tests **should be** used", which is a statement of intent, not a method.

---

## 14. Modeling time series data (pp.18–19)

### 14.1 Why model (p.18)

> "Time series models are used for a variety of reasons - **Predicting future outcomes, understanding past outcomes, making policy suggestions** and much more. These general goals of time series modeling do not vary significantly from modeling **cross-sectional or panel data**."

### 14.2 Time-domain versus frequency-domain (p.18)

> "Two broad approaches have been developed for modeling time series data, the **time-domain approach** and the **frequency-domain approach**."
> "The **time-domain approach** models future values as a **function of past values and present values**. The foundation of this approach is the **time series regression of present values of a time series on its own past values and past values of other variables**. The estimates of these regressions are often used for **forecasting** and this approach is popular in **time series econometrics**."

> [!warning] Not sufficiently covered in the provided notes
> "Two broad approaches have been developed for modeling time series data, the time-domain approach and the frequency-domain approach" — the **frequency-domain approach receives roughly two lines and is never defined** ("models ... as a function of **frequencies**" is never even stated). There is **no spectral analysis, no periodogram, no spectral density, no spectral estimation window, no mention of cycles-per-unit-time, no example, and no comparison of when to prefer one domain over the other. Only the time-domain side is supported.

### 14.3 Univariate versus multivariate time series models (p.18)

> "**Univariate** time series models are models used when the **dependent variable is a single time series**." Example: "Trying to model an individual's **heart rate per minute** using only past observations of heart rate and exogenous variables."
> "**Multivariate** time series models are used when there are **multiple dependent variables**. In addition to depending on their own past values, each series may depend on past and present values of the other series." Example: "Modeling **U.S. gross domestic product, inflation and unemployment together as endogenous variables**."

#### The univariate / multivariate examples table (p.18) — RECONSTRUCTED

> [!warning] Source table garbled in the PDF — reconstruction below
> On p.18 the table prints two column headings, "Univariate model examples" and "Multivariate model examples", but the cell contents were **interleaved by the PDF text extractor** and read as one run-on block:
> "Univariate Generalized conditional heteroscedasticity (GARCH) / Seasonal Autoregressive Integrated Moving Vector Autoregressive Models (VAR) / Average (SARIMA) / Vector Error Corection Model (VECM) / Univariate unit root tests. / Multivariate unit root tests."
> Splitting each model name back across the heading it belongs to (univariate models are *single-series*; VAR/VECM are inherently *multi-series* systems) gives the following. **This is a reconstruction, not verbatim source text.**

| Univariate model examples | Multivariate model examples |
|---|---|
| Generalized conditional heteroscedasticity (**GARCH**) | Vector Autoregressive Models (**VAR**) |
| Seasonal Autoregressive Integrated Moving Average (**SARIMA**) | Vector Error Correction Model (**VECM**) |
| Univariate unit root tests. | Multivariate unit root tests. |

> [!bug] Source spelling (p.18)
> The reconstructed multivariate cell reads "Vector Error **Corection** Model (VECM)" in the source. Corrected here to **Vector Error Correction Model**. Noted rather than silently fixed; the original spelling is retained above in the garbled-block quotation.

> [!warning] Not sufficiently covered in the provided notes
> "Vector Autoregressive Models (VAR)" / "Vector Error Correction Model (VECM)" — these appear **only inside the garbled examples table on p.18**. The notes give **no VAR equation, no lag-order selection, no stability/cointegration condition, no VECM derivation, no impulse-response or variance-decomposition interpretation, no estimation procedure, and no example**. The only other multivariate mention is the single sentence (p.24) "Box-Jenkins multivariate models: Multivariate models are used to analyze more than one time-dependent variable, such as temperature and humidity, over time."

### 14.4 Linear versus nonlinear time series models (p.19)

> "When **structural breaks** are present in time series data they can diminish the reliability of time series models that assume the model is **constant over time**. For this reason, **special models must be used** to deal with the **nonlinearities that structural breaks introduce**."

Nonlinear time series analysis focuses on (p.19):

1. Identifying the presence of structural breaks;
2. Estimating the timing of structural breaks;
3. Testing for unit roots in the presence of structural breaks;
4. Modeling data behavior **before, after and between** breaks.

> [!warning] Not sufficiently covered in the provided notes
> "When structural breaks are present in time series data they can diminish the reliability of time series models" — the four bullet points above are the **complete** treatment. **No nonlinear model class is named or written down** (no threshold/structural-break, smooth-transition, or time-varying-parameter forms), no equation, no example, no estimation method. The sentence "There are different types of nonlinear time series models built around the different natures and characteristics of the nonlinearities" is followed immediately by a *different* list (the model types in §14.5), with the types themselves never given.

### 14.5 Models of time series analysis — the seven (actually eight) types (pp.18–19)

| # | Model type | Source definition |
|---|---|---|
| 1 | **Classification** | "Identifies and assigns **categories** to the data." |
| 2 | **Curve fitting** | "Plots the data along a **curve** to study the relationships of variables within the data." |
| 3 | **Descriptive analysis** | "Identifies **patterns** in time series data, like trends, cycles or seasonal variation." |
| 4 | **Explanative analysis** | "Attempts to **understand** the data and the relationships within it, as well as **cause and effect**." |
| 5 | **Exploratory analysis** | "Highlights the **main characteristics** of the time series data, usually in a **visual format**." |
| 6 | **Forecasting** | "Predicts future data. This type is based on **historical trends**. It uses the historical data as a model for future data, predicting scenarios that could happen along future plot points." |
| 7 | **Intervention analysis** | "Studies **how an event can change** the data." |
| 8 | **Segmentation** | "**Splits the data into segments** to show the underlying properties of the source information." |

*The syllabus prompt and the source both enumerate these as "Models of time series analysis"; there are eight rows in the source, not seven.*

---

## 15. Time series vs cross-sectional vs pooled data (p.19)

> "While time series data is data collected over time, there are **different types of data that describe how and when that time data was recorded**."

| | **Time series data** | **Cross-sectional data** | **Pooled data** |
|---|---|---|---|
| Source statement | "data that is recorded over **consistent intervals of time**" | "consists of **several variables recorded at the same time**" | "a **combination of both** time series data and cross-sectional data" |
| Time dimension | Repeated measurements over time | A single point in time | Both |
| Unit of description | A measured quantity tracked through time | Individuals, companies, etc. observed once | Repeated cross-sections and/or panel units |
| Examples named | retail sales each month; quarterly sales; stock prices; interest rates (pp.14–15) | "individuals, companies, etc. at a single point in time" (p.14) | — |
| Modelling note | "these general goals ... do not vary significantly from modeling cross-sectional or **panel** data" (p.18) | — | — |

---

## 16. Stationarity and autocorrelation (pp.20–21)

### 16.1 Stationarity (p.20)

> "This is not to imply that stationarity is not an important concept in time series analysis. Many time series models are valid only under the assumption of **weak stationarity** (also known as **covariance stationarity**)."

**Weak stationarity requires only that:**

| # | Condition (source wording) |
|---|---|
| 1 | "A series has the **same finite unconditional mean and finite unconditional variance at all time periods**." |
| 2 | "That the series **autocovariances are independent of time**." |

"**Nonstationary** time series are any data series that do not meet the conditions of a weakly stationary time series."

```mermaid
flowchart LR
  A["Raw series"] --> Q{"Same mean &<br/>variance at all t ?<br/>Autocovariances<br/>independent of time ?"}
  Q -->|"Yes"| S["WEAK STATIONARY<br/>(covariance stationary)<br/>many models valid"]
  Q -->|"No"| N["NONSTATIONARY<br/>differencing required<br/>(ARIMA 'd' component)"]
```

> [!warning] Not sufficiently covered in the provided notes
> "Weak stationarity, henceforth stationarity, requires only that: • same finite unconditional mean and finite unconditional variance at all time periods • autocovariances are independent of time" — the two **conditions** are present, but **there is no ADF (augmented Dickey–Fuller) test, no unit-root test procedure, no regression form, no lag-selection rule, no critical values, no example**. Unit root testing is mentioned exactly once (p.17, "unit root tests use different regressions, statistics and distributions when a non-zero constant is included") and again as a Box–Jenkins step (p.23, "Performing unit root tests to confirm the stationarity of the time series data") — **neither instance says which test**.

### 16.2 Autocorrelation (p.20)

> "In time series data, **autocorrelation is the correlation between observations of the same dataset at different points in time**. The need for distinct time series models stems in part from the autocorrelation present in time series data."

### 16.3 Consequences for OLS (pp.20–21)

> "**Ordinary least squares assume that there is no autocorrelation in the error terms** of a series."

| Claim when autocorrelation is present | Verbatim |
|---|---|
| OLS estimators | "OLS estimators are **valid**." |
| OLS standard errors and tests | "Traditional OLS **standard errors and tests are no longer valid**." |

> [!note] Exam-critical asymmetry
> Write the pair exactly as the source has it: the **coefficients remain valid**, but the **standard errors and the tests built on them are invalid**. Losing the tests is what forces a correction method.

### 16.4 GLS / WLS — the alternative (p.21)

> "The alternative for dealing with autocorrelation in time series data is to **re-weight the data** prior to estimation."
> "One method for doing this is **generalized least squares** which apply least squares to data that has been **transformed by weights**. **Generalized least squares require that the true parameters of autocorrelation be known.**"
> "When the **covariance structure is assumed** the method is known as **weighted least squares**. Alternatively, the covariance structure can be **estimated using iterative methods**."

| Method | Where the covariance structure comes from | Source caveat |
|---|---|---|
| **Generalized least squares (GLS)** | "the **true parameters** of autocorrelation … known" | Not feasible in practice, since the true structure is unknown |
| **Weighted least squares (WLS)** | "**assumed**" covariance structure | — |
| **Iterative estimation** | "the covariance structure can be **estimated using iterative methods**" | — |

> [!warning] Not sufficiently covered in the provided notes
> "One method for doing this is generalized least squares which apply least squares to data that has been transformed by weights" — **one sentence each for GLS and WLS**. **No feasible GLS equation, no weighting matrix, no Cochrane–Orcutt, no Prais–Winsten, no White's heteroscedasticity-and-autocorrelation-consistent standard errors, no iteration formula.** Note the naming convention used here differs from other units: it is WLS = *assumed* structure, not *heteroscedastic-only*.

### 16.5 Detecting autocorrelation (p.21)

> "Detecting autocorrelation in time series data can be done in a **number of ways**. One preliminary measure for detecting autocorrelation is a **time series graph of residuals versus time**. If **no** autocorrelation is present the residuals should appear **random and scattered around zero**. If there is a **pattern** in the residuals present, then autocorrelation is likely."

> [!warning] Not sufficiently covered in the provided notes
> "…a time series graph of residuals versus time" — that is the **only detection method given** at this point (plus the Durbin–Watson formal test in §17). **No Breusch–Godfrey test, no Ljung–Box statistic as a detection device here, no runs test, no ACF-based detection here.**

---

## 17. The Durbin–Watson test (p.22) — the 6 steps

> "If the time series plot suggests autocorrelation, then further statistical tests can be used to formally test for autocorrelation."
> "The Durbin–Watson test is a test of the **null hypothesis of no first-order autocorrelation** against the alternative that the error term in one period is **negatively or positively correlated** with the error term in the previous period."

**The procedure, as printed (exam-ready):**

1. **Estimate the model using ordinary least squares.**
2. **Predict the dependent variable** using parameter estimates from step one.
3. **Square and sum the residuals.**
4. **Compute the residuals** by subtracting **predicted** dependent variables from the **observed** dependent variable.
5. **Compute the difference between the residual at each time period, $t$ and the previous time period, $t-1$. Then square the differences and find the sum.**
6. **Compute the Durbin–Watson statistic** by dividing the sum from Step Five by the sum in step four.

**Note on steps 3–4:** as printed, step 3 (square and sum) precedes step 4 (compute the residuals). Logically the residuals must be formed *before* they can be squared, so the notes have the two steps transposed; the arithmetic of step 6 needs $\sum e_t^2$ and $\sum (e_t - e_{t-1})^2$.

The statistic itself, in the only notation that can be inferred from the steps:

$$
DW \;=\; \frac{\displaystyle\sum_{t=2}^{n}\left(e_t - e_{t-1}\right)^{2}}{\displaystyle\sum_{t=1}^{n} e_t^{2}}
$$

*(notation reconstructed from the verbal steps — the source prints no equation.)*

> "**Upper and lower critical values** for the Durbin–Watson statistic **depend on the number of independent variables**."

> [!warning] Not sufficiently covered in the provided notes
> The **six steps are fully present and are the strongest single item in the TSA half of this unit** — use them verbatim. However the notes give **no critical-value table, no decision rule (no "DW < dL → reject"), no significance level, no degrees of freedom, and the formula above is my notation, not the source's.** Any question asking "at 5% significance, what do you conclude from DW = 1.8 with 3 predictors?" is **unanswerable from these notes**.

---

## 18. The Box–Jenkins ARIMA method (pp.22–23)

### 18.1 What an ARIMA model is (p.22)

> "The **Autoregressive Integrated Moving Average** Model (ARIMA) is a fundamental **univariate** time series model. The ARIMA model is made up of **three key components**:"

| Component | Source definition |
|---|---|
| **Autoregressive** | "the relationship between the current dependent variable [and] the dependent variable at **lagged time periods**." |
| **Integrated** | "refers to the use of **transforming the data by subtracting past values of a variable from the current values of a variable** in order to make the data **stationary**." |
| **Moving average** | "refers to the **dependency between the dependent variable and past values of a stochastic term**." |

```mermaid
flowchart LR
  A["ARIMA(p, d, q)"] --> AR["AUTOREGRESSIVE (p)<br/>relationship between current value<br/>and lagged time periods"]
  A --> IN["INTEGRATED (d)<br/>transform the data by subtracting past values<br/>from current values -> stationarity"]
  A --> MA["MOVING AVERAGE (q)<br/>dependency on past values<br/>of a stochastic term"]
```

### 18.2 The ARIMA(p, d, q) notation (p.22)

"The ARIMA data is described by the order of each of these components with the notation $\mathrm{ARIMA}(p, d, q)$ where:"

| Symbol | Source definition |
|---|---|
| $p$ | "is the number of **autoregressive lags** included in the model." |
| $d$ | "is the **order of differencing** used to make the data stationary." |
| $q$ | "is the number of **moving average lags** included in the model." |

> [!warning] Not sufficiently covered in the provided notes
> "The ARIMA data is described by the order of each of these components with the notation ARIMA(P, d, q)" — **the three components are described only in prose and the order notation only in words.** The notes contain **no autoregressive equation, no differencing equation, no moving-average equation, no backshift/operator notation, no sign convention on the MA coefficients (the Θ-vs-θ sign trap), and no combined ARIMA equation.** Reproduce the *definitions* and the *meaning of p, d, q*; do not attempt to write the model from these notes.

### 18.3 The Box–Jenkins method (p.22)

> "The Box–enkins method for ARIMA modeling is a procedure for consistently **identifying, estimating and evaluating** ARIMA models."

**The five steps (as printed):**

1. **Transform data** so it meets the assumption of **stationarity**.
2. **Identify initial proposals** for $p$, $d$ and $q$.
3. **Estimate the model** using the proposed $p$, $d$ and $q$.
4. **Evaluate the performance** of the proposed $p$, $d$ and $q$.
5. **Repeat steps 2–4 as needed** to improve model fit.

*(Steps 2–4, i.e. identification → estimation → evaluation, form the loop; step 1 is done once, up front.)*

```mermaid
flowchart TD
  S1["1. Transform data<br/>-> stationarity"] --> S2["2. Identify initial proposals for p, d, q"]
  S2 --> S3["3. Estimate the model<br/>using proposed p, d, q"]
  S3 --> S4["4. Evaluate the performance<br/>of proposed p, d, q"]
  S4 --> S5{"Good fit?"}
  S5 -->|"No"| S2
  S5 -->|"Yes"| DONE["Accept model -> forecast"]
```

### 18.4 Step 1 in detail — transforming the data for stationarity (p.23)

"The first step of the Box–Jenkins model involves:"

1. Performing **unit root tests** to confirm the stationarity of the time series data.
2. Taking the **proper order of differencing** in the case that the raw data is not stationary.
3. **Retesting** for stationarity after the data has been differenced.

> [!warning] Not sufficiently covered in the provided notes
> "Performing unit root tests to confirm the stationarity of the time series data" — **no unit root test is named**, no test statistic, no critical values, and no rule for deciding *how many* differences to take ("the proper order of differencing" is asserted, never determined). → See §16.1.

### 18.5 Step 2 in detail — identifying the order (p.23)

"Identifying the autoregressive and moving average orders of the ARIMA model can be done using a variety of statistical tools:"

| # | Tool named | What the notes actually say about it |
|---|---|---|
| 1 | "Patterns in the **autocorrelation function (ACF)** and the **partial autocorrelation function (PACF)**." | **The names only.** |
| 2 | "The **Box–Pierce and Box–Ljung** tests of **joint significance of autocorrelation coefficients**." | Purpose stated (joint significance of autocorrelation coefficients); no formula, no statistic, no df, no critical values. |
| 3 | "The **Akaike Information Criterion (AIC)** and **Bayesian (Schwarz) criterion (BIC or SIC)**." | Names only; no formula, no penalty description. |

> [!warning] Not sufficiently covered in the provided notes — MOST SEVERE GAP IN THE UNIT
> "Patterns in the autocorrelation function (ACF) and the partial autocorrelation function (PACF)" — this single clause is **the entirety** of the ACF/PACF treatment in 28 pages. **Entirely absent:** (a) any *definition* of the autocorrelation function as a lag-wise correlation $\rho_k$; (b) any definition of the *partial* autocorrelation function as the correlation remaining after removing the effects of intervening lags; (c) **any plot or diagram of an ACF or PACF**; (d) the **shape/sign-off convention** of ACF and PACF plots (cut-off, tail-off, damped); (e) the **standard ARIMA identification rules** (e.g. AR($p$) ⇒ PACF cut-off after lag $p$; MA($q$) ⇒ ACF cut-off after lag $q$; ARMA ⇒ both tail off); (f) any lag-selection rule or worked identification. **A question such as "given this ACF/PACF plot, identify p, d and q" is completely unanswerable from these notes.**

### 18.6 Step 3 in detail — estimation methods (p.23)

"Techniques for ARIMA model include:"

| # | Method | Notes |
|---|---|---|
| 1 | **Least squares** | "Least squares **nonlinear and linear** regression." |
| 2 | **Maximum likelihood** | "Maximum likelihood methods." |
| 3 | **Generalized method of moments** | "Generalized method of moments." |

> [!warning] Not sufficiently covered in the provided notes
> "Techniques for ARIMA model include: • Least squares nonlinear and linear regression • Maximum likelihood methods • Generalized method of moments" — a **three-item name list only**. No likelihood expression, no nonlinear least-squares iteration (conditional sum of squares vs exact likelihood), no GMM weighting matrix or moment conditions, no initial-value estimation, no backcasting, no comparison of the three.

> [!warning] Not sufficiently covered in the provided notes
> "**4. Evaluate the performance** of the proposed $p, d$ and $q$" — the step is **named in the Box–Jenkins cycle and never explained**. No residual diagnostics, no residual ACF check, no Ljung–Box application here, no $R^2$/MAE/RMSE, no information-criterion comparison rule, no over-fitting rule. Diagnostics from other units (residual-vs-time scatter) may be reused from §16.5.

---

## 19. Cross-correlation and cross-covariance functions (p.24)

> "Two key characteristics of the univariate time series model are the **autocorrelation function** and the **covariance**. The autocorrelation function measures the **correlation of a univariate series with its own past values**. The covariance measure the **joint variability of the dependent time series with other variables**."

### 19.1 Cross-correlation function (CCF)

> "The time series cross-correlation function measures the **correlation between one series at various points in time with the values in another series at various points in time**."

| Property | Source wording |
|---|---|
| Scaling | "Is **scaled with values between −1 and 1**" |
| Meaning | "Measures **how strongly** two time series are related" |
| Behaviour | "Shows **how the relationship between variables changes across time**" |

### 19.2 Cross-covariance function (CCVF)

> "The time series cross-covariance measures the **covariance between values in one time series with values of another time series**."

| Property | Source wording |
|---|---|
| Scaling | "Is an **unsealed** measure" *(sic — intended sense: not scaled to a fixed range; printed as "unsealed")* |
| Meaning | "Reflects the **direction and scale of co-movement** between two series" |

### 19.3 Box–Jenkins multivariate models (p.24)

> "Box–enkins multivariate models: **Multivariate models are used to analyze more than one time-dependent variable, such as temperature and humidity, over time.**"

One sentence. → See the VAR/VECM gap in §14.3.

---

## 20. The Holt–Winters method (p.24)

> "Holt-Winters method: The Holt-Winters method is an **exponential smoothing technique**. It is designed to **predict outcomes, provided that the data points include seasonality**."

That is the complete treatment — **one sentence, in the whole 28 pages.**

> [!warning] Not sufficiently covered in the provided notes — SEVERE GAP
> "The Holt-Winters method is an exponential smoothing technique" — **that single clause is all there is.** **Entirely absent:** (a) the **level**, **trend** and **seasonal** components and their update equations; (b) the three **smoothing/seasonality parameters** ($\alpha, \beta, \gamma$) and their admissible ranges; (c) the **additive vs multiplicative** seasonal choice and the corresponding $Y_t = T_t + S_t + I_t$ vs $Y_t = T_t \times S_t \times I_t$ forms; (d) the distinction from **simple** and **double** exponential smoothing (Holt's linear trend); (e) initialisation; (f) the requirement that **two full seasonal cycles** of data be available; (g) any worked example or comparison against SARIMA. → [[Unit-III-Univariate-Analysis]] is the correct place to source the smoothing material; **do not** invent Holt–Winters equations in an answer on the strength of this unit's notes.

---

## 21. Data cleaning — concept and the 11 quality criteria (5.6.1, pp.24–26)

> [!tip] Strongest section of the unit
> Unlike the TSA half, §5.6.1 is **well covered**: all **eleven** data-quality criteria are named *and* explained with the source's own examples, followed by missing-value indicators, four replacement methods, outlier causes and the three-phase cleaning protocol. This is where the marks are.

### 21.1 The concept (p.24)

> "In multivariate analysis there is always a **margin for potential error that does not relate to the design of the study, its conduct or its implementation** of various strategies aimed at preventing mistakes. These errors **slip through the system** and have the potential of **obfuscating the results and leading to wrong conclusions**. While it is impossible to eliminate every error…, there are several **data-cleaning strategies** that could correct these errors or **minimize their negative impact** on the study."
>
> "**Data cleaning is the process of identifying and correcting inaccurate records from a dataset** along with **recognizing unreliable or irrelevant parts of the data**. Understanding data, **cleansing data** and **dataset generation** are important first steps in **exploratory data analysis**."

"Before data can be cleaned one needs to be able to **identify if it needs to be cleaned**. This can be done be examining the **data quality criteria**."

### 21.2 The eleven data-quality criteria (pp.24–26)

| # | Criterion | Source explanation | Source example |
|---|---|---|---|
| 1 | **Validity** | "It is possible for data to be **correct, but invalid**." | "this is a correct date **1900-01-01**. However if this was the date a document was received it is likely to be **incorrect**, one is conducting historical data analysis of the beginning of the twentieth century." |
| 2 | **Accuracy** | "To determine if data is accurate one should have an **external data source to compare it to**." | "to know if an address reference code (**postal code**) is correct for an address the data would need to be compared to a **database of addresses and code**." |
| 3 | **Completeness** | "Data may have **missing values**. If the data was derived from another source one may be able to **go back and try to get the required data** or at least **understand why it was missing**." | "Otherwise one can either **leave it blank** or try to **replace it with a value derived from statistical analysis of all the other values in this field**." |
| 4 | **Consistency** | "a measure of **how the same data collected by different systems is the same or different**." | "a Bank will collect a person's **age in many different financial products**… If the person's age is the **same in all systems in all places** then it is **consistent**. However a person may give a **different age** when talking to someone in a **call centre** than when buying a **pension** where the retirement age is important to them." |
| 5 | **Uniformity** | "**Different units of measure** are used in different countries. **Dates also have different formats** and may even refer to **different calendars**. When data is brought together, they must all **conform to a common unit of measure**." | — |
| 6 | **Irrelevant data** | "By **understanding the data and framing the business problem** one can identify **fields and rows that cannot contribute to the final answer**." | "if one is searching for ideal colour combinations in **girl's winter wears** then one can probably 'safely **drop all records for boys**'." |
| 7 | **Duplicates** | "**Repeated data** can appear when combining datasets from different systems or from **human input**. The record or fields may **not be completely identical**." | "One will need to **compare records on important fields** or with a **fuzzy match**." |
| 8 | **Type conversion** | "Many data types may appear as **text**. Often this is not as useful as if they were in their **original format**." | "a number in a **numeric format can be statistically analyzed**, but this **cannot be done if it is a textual**." |
| 9 | **Syntax errors** | "often appear in **manually entered data sources** where there can be some scope to enter correct data in a **variety of ways**. **Validation in the user interface** should minimize this." | — |
| 10 | **Standardize** | "**Ensure all fields have consistent units.** This is particularly important with **internationally derived data** where **different measuring systems** are used such as **metric weights and measures**." | — |
| 11 | **Missing values** | "Missing values and **outliers can distort results** and therefore **effect how the analysis model makes predictions**. By understanding the data one can find out the **reason behind the data's absence**. The empty field could be an **optional field** from customer data input or it could be a **mutually exclusive field** paired with another where **only one contains data**." | "A field with missing data could be **null** or have an **indicator** to show the data is absent." |

### 21.3 Missing-value indicators (p.26)

The source lists four indicators that a value is absent:

| Indicator | Expansion given in the source |
|---|---|
| `NaN` | Not a Number |
| `NA` | Not applicable |
| `None` | — |
| `?` | — |

### 21.4 What to do with missing data — four replacement methods (p.26)

> "Missing data could be **ignored** or the whole record could be **dropped**. However this could **distort the results**. The alternative is to **replace** the data. There are **four methods**…"

| # | Method | Source definition |
|---|---|---|
| 1 | **Mean** | "Use the **average** value to replace missing values." |
| 2 | **Median** | "Use the **middle** value of all values to replace missing values." |
| 3 | **Mode** | "Use the **most common** value to replace missing values." |
| 4 | **Machine learning** | "Use a **machine learning algorithm to predict the missing values depending on other values in the data**." |

> [!note] The source lists "four methods" but renders them as three bullets plus a trailing sentence
> On p.26 the three summary replacements (Mean, Median, Mode) are bulleted, and the machine-learning method appears as an un-bulleted sentence immediately after. It is nonetheless the **fourth** method — hence "There are four methods".

---

## 22. Outliers, multivariate outliers, and Mahalanobis distance (pp.26–27)

### 22.1 Detecting outliers — definition and causes (p.26)

> "**Outliers are extreme values on one variable (univariate outlier) or a combination of variables (multivariate outlier), that distort or obscure the results of analyses.**"

**Outliers can be the result of:**

| # | Cause (source wording) |
|---|---|
| 1 | "**Data entry errors**" |
| 2 | "**Invalid missing data coding**" *(printed as "Invalid mişsing data coding")* |
| 3 | "The **participant did not complete the task/measure correctly**" |
| 4 | "**Case sampled is not from the intended population**" |
| 5 | "Case sampled **is** from the intended population, but simply **represents an extreme value** within that population i.e. a **genuine outlier**." |

> [!note] Item 5 is the pivot
> Cause 5 is a *genuine* extreme, not an error — and §23's treatment phase depends on this distinction ("keeping the data unchanged is implemented towards true values"). A genuine extreme must **not** be deleted.

### 22.2 Multivariate outliers (p.26)

| # | Statement |
|---|---|
| 1 | "Outliers across **two or more variables**." |
| 2 | "**Larger values** are more outlying." |
| 3 | "Best assessed using **formal statistical procedures rather than graphical methods** of detection." |
| 4 | "**Mahalanobis distance is the distance of a case from the centroid of the remaining cases** (centroid is the **intersection of the variable means**)." |
| 5 | "The MD is tested using a **chi-squared ($\chi^2$) distribution**, with a **conservative value of alpha** (usually $p < .001$)." |

> [!bug] Source glyph loss (p.26) — repaired
> The source prints "The MD is tested using a chi squared **(x )** distribution, with a conservative value of **alpha** (usually **p<.001**)". Both the $\chi^2$ symbol and the alpha glyph were lost in extraction. Repaired to: "tested using a chi-squared (χ²) distribution, with a conservative value of alpha (usually $p < .001$)".

### 22.3 Mahalanobis distance — what is and is not given

| Given by the source | Absent from the source |
|---|---|
| Verbal definition: "the distance of a case from the **centroid** of the remaining cases" | **The formula** — no $D^2 = (\mathbf{x} - \bar{\mathbf{x}})^\top S^{-1}(\mathbf{x} - \bar{\mathbf{x}})$ appears anywhere |
| The centroid is defined: "the **intersection of the variable means**" | Which covariance matrix $S$ (all cases, or the *remaining* cases with the case left out) |
| Decision reference distribution: **chi-squared** | How many degrees of freedom $\chi^2$ has (the source never states it) |
| Decision threshold: "a **conservative value of alpha (usually $p < .001$)**" | The full $\chi^2$ critical-value table |
| That larger values are more outlying | Any worked example with numbers |

> [!warning] Not sufficiently covered in the provided notes
> "Mahalanobis distance is the distance of a case from the centroid of the remaining cases" — a **verbal definition plus one sentence about the $\chi^2$ test**. **No formula, no degrees of freedom, no worked computation, no worked example.** The $\chi^2$ df cannot be recovered from the notes; do not assert one from this unit alone.

---

## 23. Steps in data cleaning — the three phases (pp.27–28)

```mermaid
flowchart LR
  A["1. SCREENING PHASE<br/>detect & distinguish<br/>5 types of anomalous data"]
  A --> B["2. DIAGNOSTIC PHASE<br/>determine the NATURE<br/>of each suspected point"]
  B --> C["3. TREATMENT PHASE<br/>each point is an error,<br/>a missing value, or a true value"]
  C --> D["only 3 options:<br/>CORRECT · DELETE · KEEP"]
  D --> E["additional screening for<br/>unaccounted influences"]
```

### 23.1 Phase 1 — Screening (p.27)

> "During the data screening process in a multivariate analysis, one has to detect and distinguish **five basic types of anomalous data**: **Lacking data, excessive data, outliers and inconsistencies, strange patterns and distributions, unexpected analysis results and other types of interferences and potential errors**. Screening methods can be **statistical and non-statistical**."

Read as a list, the five types are:

| # | Type of anomalous data |
|---|---|
| 1 | **Lacking data** |
| 2 | **Excessive data** |
| 3 | **Outliers and inconsistencies** |
| 4 | **Strange patterns and distributions** |
| 5 | **Unexpected analysis results and other types of interferences and potential errors** |

> [!note] On erroneous *inliers* (p.27)
> "**Remeasurement** is a recommended strategy to deal with **erroneous inliers**, but it is not always feasible. Another strategy involves **examination of a multitude of inliers** in order to approximately estimate the number of potential errors in the analysis."
> *An inlier is a point that looks ordinary but is wrong — the mirror image of an outlier. The source names the remedy but does not define "inlier" explicitly.*

**Screening methods listed (p.27):**

| # | Screening method |
|---|---|
| 1 | "Checking data for **double entry**." |
| 2 | "**Frequency distributions**." |
| 3 | "**Graphical presentation and exploration** of the datasets using **histograms, diagrams, scatter plots**, etc." |
| 4 | "**Cross-tabulations**." |
| 5 | "**Statistical methods for outlier detection**." |

### 23.2 Phase 2 — Diagnostic (p.27)

> "After the suspected erroneous data points have been identified in the screening phase, it is necessary to **determine their nature**. There are several potential outcomes of this process."

| # | Diagnostic outcome | Source wording |
|---|---|---|
| 1 | **Erroneous** | "the data points could be **erroneous**" |
| 2 | **Normal** | "**normal** (if the expectations were incorrect)" |
| 3 | **True extreme** | "**true extreme**" |
| 4 | **Undecided** | "**undecided** (without any explanation or reason for the extremity to occur)" |

Further diagnostic notes:

- "Some of these data points can be singled out on the grounds of being **logically or biologically impossible**."
- "In many cases, **several diagnostic procedures may be required** in order to determine the true nature of every troublesome data pattern."
- "Depending on the number and nature of errors in a multivariate data, the analyst might be required to **reconsider their expectations for the results**. In addition, **quality control procedures may need to be reviewed and adjusted**."

### 23.3 Phase 3 — Treatment (p.28)

> "After the diagnostic stage is completed, all of the possible suspected errors in a multivariate data are identified either as **actual errors, missing values or true values**. There are only **three options** to deal with each: **correcting, deleting or keeping the data unchanged**."

| Option | When the source says to use it |
|---|---|
| **Correct** | Errors that are correctable (typos, wrong coding) — implied by "correcting… the errors" |
| **Delete** | Actual errors that cannot be corrected; and records dropped for missing data (§21.4) |
| **Keep unchanged** | "The latter is implemented towards **true values**, as **removing true extremes from the research would inevitably obfuscate results**." |

And the absolute rule:

> "Values that are **physically or logically impossible are never left unchanged**."

Finally: "in order to ensure that the results of the research are accurate, an **additional screening must be made** for any **extraneous influences** that could have been unaccounted for."

---

## 24. Data cleaning using time-based indexing, visualizing, grouping and resampling (5.6.2, p.28)

> [!bug] Heading typo corrected (p.28)
> The source heading reads "5.6.2 Data Cleaning using Time-based Indexing, Visualizing, Grouping and **Resembling**". The syllabus term is **Resampling**, and the body text repeats the same slip: "If data has multiple errors then it could **is good idea to resemble the data** to get data again in required form." Corrected to **Resampling** throughout; both original spellings are recorded here rather than silently fixed.

> [!warning] Not sufficiently covered in the provided notes — the thinnest section of the unit
> This subsection is **fifteen lines** covering four named operations. What the notes actually say, in full:
> • "**Time-based indexing** can help to **classify data based on time slices/range** to **identify incorrect data**."
> • "**Grouping** of data can help to find **similarity and dissimilarity or non-association** among the data."
> • "If data has multiple errors then it could is good idea to **resample** the data to get data **again in required form**."
> • "By analyzing and visualizing the data using statistical methods such as **mean, standard deviation, range or quantiles**, one can find values that are **unexpected and thus erroneous**."
> • "For example, by visualizing the **average income across the countries**, one might see there are some **outliers**. Some countries have people who earn much more than anyone else. Those outliers are **worth investigating and are not necessarily incorrect data**."
> • "Visualizations can also reveal outliers that could potentially **skew the results**."
>
> **Entirely absent:** any definition or method of *resampling* (no downsampling rule, no upsampling/interpolation, no choice of aggregation function, no treatment of the resulting loss of information, no code); no indexing scheme (no frequency rule, no gap-filling rule); no visualization method (the "statistical methods such as mean, standard deviation, range or quantiles" are *summary statistics*, not visual techniques, and the notes never name a plot type); no grouping method (no number-of-clusters rule, no linkage choice). **The source itself treats resampling only as a vague wish** — "it could is good idea to resample the data to get data again in required form" — with no mechanism whatever.

### 24.1 ILLUSTRATIVE pandas run — time-based indexing and resampling

> [!note] Illustrative, not from the notes
> The code below is **not in the source document**. It exists only to make "time-based indexing" and "resampling" concrete, and was actually executed. Values are invented; the pandas calls are the standard library behaviour, not anything the notes teach.

```python
import pandas as pd

idx = pd.date_range("2023-01-31", periods=24, freq="ME")   # monthly index
vals = [100, 92, 96, 101, 104, 110, 108, 103, 99, 95, 101, 118,
        104, 97, 101, 106, 109, 115, 112, 107, 103, 99, 106, 126]
ts = pd.Series(vals, index=idx, name="Activity")

print(ts.resample("YE").mean().round(2))     # monthly -> annual
print(ts.resample("QE").mean().round(2))     # monthly -> quarterly
print(ts.index.year[:4].tolist())            # time-based indexing -> labels
```

**Actual output produced (pandas 3.0.6):**

```
2023-12-31    102.25
2024-12-31    107.08
Freq: YE-DEC

2023-03-31     96.00
2023-06-30    105.00
2023-09-30    103.33
2023-12-31    104.67
2024-03-31    100.67
2024-06-30    110.00
2024-09-30    107.33
2024-12-31    110.33
Freq: QE-DEC

[2023, 2023, 2023, 2023]
```

Two observations the source's sentence would support: the annual mean differs from the quarterly means (a **resampling choice changes the values you get**), and the December spike appears inside the 2023-12-31 annual figure (a **summary statistic can hide an outlier**, exactly the risk in the source's average-income example).

---

## 25. Important exam points (unit-wide)

**Structure and the five relationships (5.1)**

- Start from $X \to Y$ = "Statistical relationship – 1"; a third variable creates relationships numbered 2–7 in the source's figures.
- Two rules outrank the names: (1) the relationship must answer the analysis question, (2) it must reflect the data.
- **Covariate correlated with X** → the coefficient for X is the *marginal, unique* effect; watch for **multicollinearity**; test by including X and Z together, then **re-running without Z**. Example: altitude → potassium, with moisture as Z (water flows downhill).
- **Covariate independent of X** → adding Z makes X–Y *more significant* because Z removes unexplained variance from the *denominator* of the test statistic; test by **hierarchical regression** (add each predictor in a separate step). Example: experimental manipulation → response time, controlling finger dexterity.
- **Spurious relationship** → confounder attached to **both** X and Y; ice-cream / shark attacks / temperature; **hard to distinguish from relationship 1 by testing alone**.
- **Mediation** → a causal **chain** $X \to Z \to Y$ plus a direct $X \to Y$; two effects (indirect through Z, direct); test by a series of regressions or path analysis. Example: stress → depression via stress hormones.
- **Moderation** → Z changes the **effect** of X on Y, not Y itself; X and Z *may* be correlated; test with an **interaction term**. Example: depression → physical health, moderated by poverty status. "An entirely different beast than mediation."
- All five can co-exist in a model with more than two predictors.

**Technique classification (5.1, pp.6–10)**

- One question splits everything: **are the variables dependent on each other?** → Dependence vs Interdependence.
- **Dependence**: multiple regression, conjoint analysis, multiple discriminant analysis, linear probability model, MANOVA, canonical correlation analysis, structural equation modeling.
- **Interdependence**: factor analysis, cluster analysis, multidimensional scaling, correspondence analysis.
- The two equations you must be able to write:
  - Discriminant: $F = B_0 + B_1X_1 + B_2X_2 + \dots + B_pX_p + \varepsilon$
  - LPM: $\mathrm{Died}_i = B_0 + B_1\,\mathrm{age}_i + \varepsilon_i$, interpreted as a change in **probability** per unit of $X$.
- MANOVA constraints: independent variables **categorical**, dependent variables **metric** (≥ 2).
- MDS input is the **proximity matrix** (from experiments or from a correlation matrix); factor analysis = "dimension reduction" (PCA + common factor analysis); cluster analysis has **no prior** membership information; correspondence analysis visualises rows and columns of a **non-negative** table.
- **Interpretation of results** must highlight: multivariate test statistics, degrees of freedom, appropriate test statistic, calculated p-value — and **reliability and validity are the most important determining factors**.
- The parametric / non-parametric 5-row table (interval-ratio vs nominal-ordinal; outliers absent vs present; uniform vs nonuniform; equal vs unequal variance; large vs small sample) is directly examinable.

**Causal explanations (5.2)**

- Science is **deterministic** in intent but causal claims are **probabilistic** — historians prefer "influence", "may cause".
- Three conditions: **correlation**, **temporal order**, **theoretical generalization** (implicit but essential).
- Seven pitfalls: correlation ≠ cause (necessary, not sufficient); effect before cause; reductionism; indiscriminate pluralism; fallacy of identity; responsibility-as-cause; mechanistic cause (isolating interacting causes).
- Four social causal claims to test — including **"New market conditions cause changes in systems of norms."**

**Contingency tables and longitudinal data (5.3, 5.4)**

- Three-way table: $X(1..I)$, $Y(1..J)$, $Z(1..K)$; one count per triplet, sample size $n$.
- **Partial tables**: $I$ tables of $Y \times Z$; $J$ tables of $X \times Z$; $K$ tables of $X \times Y$.
- Longitudinal = same information on the same subjects at multiple points in time; primary advantage is that it can **measure change**.
- Three benefits: incident events recorded · prospective ascertainment of exposure (alleviates **recall bias**) · measurement of **individual** change.
- Longitudinal data extend into the past → **evaluate a policy before and after** it was introduced.

**Time series (5.5)**

- Definition, decomposition (**trend / seasonal / irregular**), and the "first questions": trend, seasonality, outliers (far from other data, not from a line), long-run cycle, constant variance, abrupt changes, stock-vs-flow.
- **Order matters** — reordering changes the meaning. Properties: measured **sequentially**; **one measurement per time unit**.
- Simple forecasts: average, moving average, naive — each a different assumption.
- Patterns: trend (up/down) · seasonal effect (fixed frequency; trading-day and moving-holiday effects) · cycle (non-fixed magnitude, > 1 year, not repetitive, external) · seasonality sources (natural, business/administrative, social/cultural, moving holiday) · irregular = what remains after seasonal and trend are removed.
- Graphs detect mean-reversion/explosive behaviour, trend, seasonality and structural breaks; mean-reverting matters because **unit root tests differ when a non-zero constant is included**; structural breaks in the mean appear as sudden level shifts.
- Two forecasting goals: **identify patterns**, then **use them to forecast**.
- Model taxonomy (8): classification, curve fitting, descriptive, explanative, exploratory, forecasting, intervention analysis, segmentation.
- Weak stationarity = same finite unconditional mean and variance at all periods + autocovariances independent of time.
- Autocorrelation consequences: **OLS estimators valid; OLS standard errors and tests invalid**.
- Detection: residuals-vs-time plot — random scatter around zero means none; a pattern means likely.
- **Durbin–Watson, 6 steps** — the single best-supported procedure in the TSA half.
- ARIMA = autoregressive (lagged values) + integrated (differencing to stationarity) + moving average (past stochastic term); $\mathrm{ARIMA}(p,d,q)$ with $p$ = AR lags, $d$ = differencing order, $q$ = MA lags.
- Box–Jenkins 5 steps: transform → identify $p,d,q$ → estimate → evaluate → **repeat 2–4**.
- Estimation: least squares (linear/nonlinear), maximum likelihood, generalized method of moments.
- Cross-correlation: scaled **−1 to 1**, strength of relationship, change across time. Cross-covariance: **unscaled**, direction and scale of co-movement.
- Holt–Winters: exponential smoothing **"provided that the data points include seasonality"** — that is the whole of it.

**Data cleaning (5.6) — best-covered section**

- Data cleaning = identifying and correcting inaccurate records + recognising unreliable or irrelevant parts; an early step in **EDA**.
- Eleven criteria: validity · accuracy · completeness · consistency · uniformity · irrelevant data · duplicates · type conversion · syntax errors · standardize · missing values. Learn one example each (1900-01-01; postal-code database; call-centre vs pension age; girl's winter wear; metric weights; fuzzy match).
- Missing-value indicators: `NaN`, `NA`, `None`, `?`.
- Four replacement methods: mean, median, mode, machine-learning prediction.
- Outlier causes: data entry error · invalid missing-data coding · task not completed correctly · not from the intended population · **genuine extreme within the intended population**.
- Multivariate outliers: larger values more outlying; use **formal procedures not graphics**; **Mahalanobis distance** from the centroid (intersection of variable means), tested with **$\chi^2$** at a conservative alpha, usually $p < .001$.
- Three phases: **Screening → Diagnostic → Treatment**; treatment options are exactly **correct / delete / keep**, "keep" reserved for true values, and physically or logically impossible values are **never** left unchanged.
- 5.6.2: time-based indexing classifies by time slice/range; grouping finds similarity, dissimilarity or non-association; resampling gets data "again in required form".

---

## 26. Self-test

> [!success]- 1. Define multivariate analysis, and why does the source say the real world is multivariate?
> "A statistical procedure for analysis of data involving more than one type of measurement or observation… where more than one dependent variable is analyzed simultaneously with other variables." Because "the majority of the problems in the real world are multivariate" — e.g. weather cannot be predicted from season alone, since pollution, humidity and precipitation also matter. (Do **not** quote the garbled "multiple dependent variables resulting in one outcome" sentence.)

> [!success]- 2. A third variable Z correlates with X. What exactly does the regression coefficient for X now represent, and what is the danger?
> The **marginal, unique effect** of X on Y *after controlling for Z* — not the full effect of X on Y. The danger is **multicollinearity**: as the X–Z correlation becomes too high "the model has problems calculating estimates".

> [!success]- 3. How do you test the "covariate correlated with X" relationship?
> Include X and Z in a model together, then **rerun the model without Z** and see how much X's coefficient changes. The source's example is altitude (X), moisture (Z) and potassium (Y) in soil cores.

> [!success]- 4. What is the *hierarchical regression* procedure, and for which of the five relationships is it the stated test?
> Add each predictor in a **separate step**. It is the test for a **covariate independent of X** (relationship 2) — the finger-dexterity / response-time example.

> [!success]- 5. Explain the ice-cream and shark-attack example and why the notes warn it is hard to diagnose.
> Ice-cream consumption (X) predicts shark attacks (Y), but the **confounder is temperature (Z)**, which raises both — people eat more ice cream and swim more in hot months. It is hard to diagnose because it "can be difficult to distinguish between this relationship and #1 above through testing alone"; one must entertain spuriousness and question the results.

> [!success]- 6. Distinguish mediation and moderation by arrow pattern, and give each test.
> **Mediation** is the chain $X \to Z \to Y$ *plus* a direct $X \to Y$, giving an indirect effect through Z and a direct effect; tested by a series of regressions or path analysis (modern practice: test the strength of the indirect effect). **Moderation** means the *effect* of X on Y differs by the value of Z — Z has no arrow into Y and X and Z need not be uncorrelated; tested by an **interaction term**. Source examples: stress/depression via stress hormones (mediation); depression/physical health moderated by poverty status (moderation).

> [!success]- 7. Give the five central goals of multivariate analysis.
> Data reduction or structural simplification · sorting and grouping · investigation of dependence among variables · prediction relationships between variables · hypothesis construction and testing.

> [!success]- 8. What single question separates dependence from interdependence techniques, and what does each side study?
> "Are the involved variables dependent on each other or not?" **Dependence** looks at cause and effect — can independent variables explain, describe or predict a dependent variable (e.g. weight from height and age). **Interdependence** studies the structure of the dataset; the variables "cannot be classified as either dependent or independent".

> [!success]- 9. Write the multiple discriminant equation and define every symbol.
> $F = B_0 + B_1X_1 + B_2X_2 + \dots + B_pX_p + \varepsilon$, where $F$ is a latent variable formed by the linear combination of the dependent variable; $X_1 \dots X_p$ are the $p$ independent variables; $\varepsilon$ is the error term; $B_0, B_1, \dots B_p$ are the discriminant coefficients.

> [!success]- 10. Write the linear probability model and explain how its coefficient is read.
> $\mathrm{Died}_i = B_0 + B_1\,\mathrm{age}_i + \varepsilon_i$. Since Y is an indicator, $E[Y \mid X]$ is the proportion of 1s given X, i.e. a probability; so $\hat\beta_1$ is read as "the change in the probability of death for an additional year of age".

> [!success]- 11. State the MANOVA design constraints and its hypothesis.
> The independent variables must be **categorical** and the dependent variables **metric**, with two or more dependent variables; the hypothesis concerns a **comparison of vectors of group means**; the calculations extend the general linear model used for ANOVA.

> [!success]- 12. What is a proximity matrix and which technique consumes it?
> The table of distances between objects, arising "either directly from experiments or indirectly as a correlation matrix" — it is the input to **multidimensional scaling**, which "creates a map displaying the relative positions of several objects".

> [!success]- 13. What must be highlighted when interpreting multivariate results?
> The multivariate test statistics used, the degrees of freedom, the appropriate test statistic, and the calculated p-value — with the key closing point that **"reliability and validity of the test are the most important determining factors"**.

> [!success]- 14. Write the parametric vs non-parametric contrast (all five rows).
> interval/ratio vs nominal/ordinal scale · outliers absent vs outliers present · uniformly vs non-uniformly distributed data · equal vs unequal variance · usually large vs small sample size.

> [!success]- 15. What three conditions must hold to establish a causal relationship?
> A **correlation** between the events; a **proper temporal relationship** with the cause occurring before the effect; and a **theoretical generalization** connecting them — usually implicit but "an essential part of every logically valid causal explanation".

> [!success]- 16. Why is correlation necessary but not sufficient for causation?
> "Correlation by itself can never establish cause. It **can disestablish a cause** but a correlation can occur without a cause." Correlation is only a **necessary** component of a causal explanation, never a sufficient one. (And the biggest danger is connections: A occurring before B does not mean A caused B.)

> [!success]- 17. Name the seven logical pitfalls in causal reasoning.
> (1) Mistaking correlation for cause; (2) putting effect before the cause; (3) reductionism — confusing a probable cause with the prime cause; (4) indiscriminate pluralism — unweighted, undefined factors; (5) fallacy of identity — assuming a cause resembles its effect; (6) fallacy of responsibility as a cause — merging "why did it happen?" with "who is to blame?"; (7) fallacy of mechanistic cause — isolating causes that in fact interact.

> [!success]- 18. What defines a longitudinal dataset, and what are its three stated benefits?
> It tracks the same type of information on the same subjects at multiple points in time. Benefits: **incident events are recorded**; **prospective ascertainment of exposure factors** (alleviating recall bias); **measurement of individual change in outcomes**. Its primary advantage is that it can measure change, and because it extends into the past it can evaluate a policy before and after.

> [!success]- 19. Decompose an observed time series and define each part.
> **Trend** (long-term direction), **seasonal** (systematic, calendar-related movements), **irregular** (unsystematic, short-term fluctuations) — the irregular component being what remains after the seasonal and trend components have been estimated and removed. The patterns section adds **cycle** (rises and falls, non-fixed magnitudes, lasting more than a calendar year, not repetitive).

> [!success]- 20. Define a seasonal effect, and what is a "moving holiday" effect?
> A seasonal pattern is a fluctuation caused by calendar-related events, with **fixed frequency** — always starting and ending in the same period of a week or year. A **moving holiday effect** is calendar-related and systematic but **not stable in its annual timing**: the holiday occurs every year but its exact date shifts (Easter, Chinese New Year).

> [!success]- 21. State the three simple forecast methods and the assumption behind each.
> **Average** — a future event is best described by the average of all past events. **Moving average** — the average over a predefined number of *recent* values rather than all past events. **Naive** — the next event equals the most recent one.

> [!success]- 22. What is weak (covariance) stationarity?
> A series has the **same finite unconditional mean and finite unconditional variance at all time periods**, and its **autocovariances are independent of time**. Anything failing these is nonstationary. (The notes give no unit root test.)

> [!success]- 23. What exactly happens to OLS when autocorrelation is present?
> "OLS estimators are **valid**" but "traditional OLS **standard errors and tests are no longer valid**." The alternative is to re-weight the data: **generalized least squares** if the true autocorrelation parameters are known, **weighted least squares** when the covariance structure is assumed, or iterative estimation of the covariance structure.

> [!success]- 24. How do you detect autocorrelation?
> Plot the **residuals against time**. Random scatter around zero indicates none; a visible pattern in the residuals indicates autocorrelation is likely. Then use the Durbin–Watson test formally.

> [!success]- 25. Give the six Durbin–Watson steps.
> (1) Estimate the model by OLS. (2) Predict the dependent variable from the step-1 estimates. (3) Square and sum the residuals. (4) Compute the residuals as observed minus predicted. (5) Compute $e_t - e_{t-1}$ for each period, square, and sum. (6) Divide the step-5 sum by the step-4 sum. Upper and lower critical values depend on the number of independent variables.
> *Note: as printed, steps 3 and 4 are transposed, and the notes give no critical values or decision rule.*

> [!success]- 26. What are the three ARIMA components and what do $p$, $d$, $q$ mean?
> **Autoregressive** — the relationship between the current value and lagged values of the dependent variable. **Integrated** — transforming the data by subtracting past values from current values to achieve stationarity. **Moving average** — dependency on past values of a stochastic term. And $p$ = number of autoregressive lags, $d$ = order of differencing, $q$ = number of moving average lags.

> [!success]- 27. List the five Box–Jenkins steps and the three estimation methods.
> Steps: (1) transform the data for stationarity; (2) identify initial proposals for $p, d, q$; (3) estimate the model; (4) evaluate the performance; (5) **repeat steps 2–4** as needed. Estimation: least squares (linear and nonlinear), maximum likelihood, generalized method of moments.

> [!success]- 28. What tools does the source list for identifying the ARIMA order?
> "Patterns in the **ACF** and the **PACF**"; the **Box–Pierce** and **Box–Ljung** tests of joint significance of autocorrelation coefficients; and the **AIC** and **BIC (SIC)**. — and note the notes say *nothing else* about ACF/PACF.

> [!success]- 29. How do cross-correlation and cross-covariance functions differ?
> The **cross-correlation function** is **scaled, with values between −1 and 1**; it measures how strongly two series are related and shows how the relationship changes across time. The **cross-covariance function** is **unscaled** and reflects the **direction and scale of co-movement** between two series.

> [!success]- 30. What is the Holt–Winters method, according to the notes?
> An **exponential smoothing technique**, "designed to predict outcomes, **provided that the data points include seasonality**". That single sentence is the entire treatment — no components, no parameters, no example.

> [!success]- 31. What is data cleaning, and why must you first assess data quality?
> "The process of identifying and correcting **inaccurate records** from a dataset along with recognizing **unreliable or irrelevant parts** of the data." You must first assess quality because "before data can be cleaned one needs to be able to identify **if it needs to be cleaned**" — done by examining the data quality criteria.

> [!success]- 32. Give the eleven data quality criteria with one example each.
> **Validity** (1900-01-01 is a correct date but invalid for twentieth-century document analysis) · **Accuracy** (verify a postal code against a database of addresses) · **Completeness** (missing values; go back to the source or explain why it is missing) · **Consistency** (a person's age should match across the bank's call centre and pension systems) · **Uniformity** (different countries' units, date formats and calendars must be made common) · **Irrelevant data** (drop boys' records when analysing girls' winter wear) · **Duplicates** (repeated data from combined systems or human input; compare on important fields or fuzzy match) · **Type conversion** (a number stored as text cannot be analysed statistically) · **Syntax errors** (manual entry allows many forms; user-interface validation should minimise them) · **Standardize** (consistent units, e.g. metric vs imperial) · **Missing values** (may distort results and affect model predictions; find the reason for the absence).

> [!success]- 33. Name the four missing-value indicators and the four replacement methods.
> Indicators: `NaN` (Not a Number), `NA` (Not applicable), `None`, `?`. Replacement: **mean**, **median**, **mode**, and **a machine-learning algorithm predicting the value from other values in the data**. Ignoring the missing data or dropping the whole record "could distort the results".

> [!success]- 34. What five causes can produce an outlier? Which one is not an error?
> Data entry errors · invalid missing-data coding · the participant did not complete the task/measure correctly · the case is not from the intended population · the case *is* from the intended population but is simply a genuine extreme value. The **fifth is not an error**, and removing true extremes "would inevitably obfuscate results".

> [!success]- 35. What is Mahalanobis distance and how is it tested?
> "The **distance of a case from the centroid of the remaining cases**" — the centroid being the intersection of the variable means. It is tested using a **chi-squared ($\chi^2$) distribution** with a conservative alpha, usually **$p < .001$**. Multivariate outliers are best assessed by formal statistical procedures rather than graphics, and larger values are more outlying. *(The notes give no formula and no degrees of freedom.)*

> [!success]- 36. Name the three phases of data cleaning and what happens in each.
> **Screening** — detect and distinguish five types of anomalous data, using statistical or non-statistical methods (double-entry checks, frequency distributions, histograms/diagrams/scatter plots, cross-tabulations, statistical outlier tests). **Diagnostic** — determine the *nature* of each suspect point: erroneous, normal, true extreme, or undecided. **Treatment** — every point is now an actual error, a missing value or a true value, so there are only three options: **correct, delete, or keep** (keep is for true values; physically or logically impossible values are never left unchanged). A final additional screening then checks for unaccounted influences.

> [!success]- 37. What do time-based indexing, grouping and resampling each do, per 5.6.2?
> **Time-based indexing** classifies data by time slices/ranges to identify incorrect data. **Grouping** finds similarity, dissimilarity or non-association among the data. **Resampling** (printed "resembling") re-obtains the data in the required form. Analysing and visualising with mean, standard deviation, range or quantiles reveals values that are unexpected and thus erroneous — e.g. average income across countries revealing outliers that are "worth investigating and are **not necessarily incorrect data**".

---

## Source-defect ledger

| Location | Issue | Handling in this note |
|---|---|---|
| p.1 | "multiple dependent variables resulting in one outcome" contradicts the correct definition later in the same paragraph | Flagged; correct definition given as primary |
| pp.2–3 | The "Covariate correlated with X" bullet block is printed **twice** | Consolidated once; duplication noted |
| p.7 | Discriminant equation printed in plain text | Reproduced in LaTeX with a symbol table |
| p.9 | Second variable-set size lost from the CCA sentence | Reconstructed as $q$ from "$pq$ is large"; flagged |
| p.10 | "Calculated p-value (p < x)" — symbol lost | Read as $p < \alpha$; flagged |
| p.11 | Latin tag "pro hoc, propter hoc" (item 2) is probably "post hoc, propter hoc" | **Preserved as printed**, typo flagged, not silently fixed |
| p.13 | Longitudinal header prints "Grade" instead of "Grade3" | Repaired to Grade3; all data values untouched |
| p.15 | "Stock and flow" — only **stock** is defined; **flow** is never defined | Gap callout in §10.4 |
| p.15 | The IoT / failing-sensor / missing-data example is attached to the definition of **regular** series, but describes irregular spacing | Flagged in §10.7 |
| p.17 | "Mean reverting data **rectums**" for "returns" | Silent-corrected in prose, noted |
| p.18 | Univariate/multivariate model table **garbled by the PDF extractor** | Reconstructed table + explicit warning callout |
| p.18 | "Vector Error **Corection** Model" | Corrected to "Correction" and flagged |
| p.19 | "nonlinear time series models" named but none ever listed; the list that follows is the *model types* | Gap callout in §14.4 |
| p.24 | "unsealed measure" for the cross-covariance function | Quoted as printed with an interpretive note |
| p.26 | "$\chi^2$" and alpha symbols lost in "chi squared (x )" | Repaired to chi-squared (χ²), alpha; flagged |
| p.26 | "Invalid **mişsing** data coding" | Silent-corrected to "missing" |
| p.28 | Heading says "**Resembling**"; syllabus says Resampling; body repeats "it could is good idea to resemble" | Corrected to **Resampling**; both original spellings recorded |

---

## Questions for Unit V — Multivariate and Time Series Analysis

Source: `DEV Unit V MULTIVARIATE AND TIME SERIES ANALYSIS.pdf` (28 pp)

| Rank | Priority | Potential 15-mark question | Topics | Source | Answer lives in | Status |
|---|---|---|---|---|---|---|
| 1 | 🔴 Very High | **Explain introducing a third variable. Explain the five common relationships among three variables in a statistical model with diagrams.** | Covariate correlated / independent; spurious; mediation; moderation | p.1–5 | §2 | ⬜ |
| 2 | 🔴 Very High | **Explain the objectives of multivariate analysis and classify the techniques into dependence techniques and interdependence techniques.** | 5 objectives; 7 + 4 techniques | p.6–10 | §3–§4 | ⬜ |
| 3 | 🔴 Very High | **Explain the fundamentals of time series analysis and the characteristics of time series data.** | TSA definition; 7 first questions; order matters; regular/irregular | p.14–15 | §10 | ⬜ |
| 4 | 🔴 Very High | **Explain time series patterns: trend, seasonal effects and seasonal adjustment, cycles, seasonality and the irregular component.** | 4 components; moving holiday; trading day | p.16–17 | §12 | ⬜ |
| 5 | 🔴 Very High | **Explain the Box–Jenkins ARIMA method: what an ARIMA model is, its components, and the steps of the Box–Jenkins method.** | ARIMA(p,d,q); 3 components; 5 steps | p.22–23 | §18 | ⬜ |
| 6 | 🔴 Very High | **Explain data cleaning: the data quality criteria, missing values, outlier detection and the three phases of data cleaning.** | 5 criteria; missing values; 3 phases | p.24–28 | §21, §23 | ⬜ |
| 7 | 🔴 Very High | **Explain the Durbin–Watson test for autocorrelation with its steps.** ⚠️ *The 6 steps ARE present; the formula and decision rule are ABSENT.* | 6-step procedure | p.22 | §17 | ⬜ |
| 8 | 🔴 Very High | **Explain longitudinal data and the advantages of longitudinal studies.** | Definition; grade table; 3 benefits | p.13 | §9 | ⬜ |
| 9 | 🟠 High | **Explain causal explanations, the conditions for establishing a causal relationship, and the logical pitfalls in causal inference.** | 3 conditions; 7 fallacies; social claims | p.11–12 | §7 | ⬜ |
| 10 | 🟠 High | **Explain three-variable contingency tables and partial tables.** | $I\times J\times K$; 3 partial views | p.12 | §8 | ⬜ |
| 11 | 🟠 High | **Explain stationarity, mean reverting data and structural breaks.** | Weak stationarity; structural breaks | p.18, p.20 | §13, §16 | ⬜ |
| 12 | 🟠 High | **Explain simple forecasting methods: average, moving average and the naive method.** | 3 methods | p.16 | §11 | ⬜ |
| 13 | 🟠 High | **Explain modeling time series data: time-domain vs frequency-domain, univariate vs multivariate, and linear vs nonlinear models.** ⚠️ *Frequency-domain is 2 lines; the model table was garbled in the PDF and has been reconstructed.* | 3 dichotomies; 8 model types | p.18–19 | §14 | ⬜ |
| 14 | 🟠 High | **Explain parametric and non-parametric tests and the applications of multivariate analysis.** | 5-row comparison table | p.10–11 | §6 | ⬜ |
| 15 | 🟡 Medium | **Explain cross-correlation and cross-covariance functions.** | Scaling contrast; direction of co-movement | p.24 | §19 | ⬜ |
| 16 | 🟡 Medium | **Explain multivariate outliers and the Mahalanobis distance.** ⚠️ *Defined verbally; **NO formula**.* | Centroid distance; χ² at p<.001 | p.26 | §22 | ⬜ |
| 17 | 🟡 Medium | **Explain the dependence techniques in detail: multiple regression, conjoint analysis, multiple discriminant analysis, the linear probability model and MANOVA.** | 5 techniques; 2 equations | p.7–8 | §4 | ⬜ |
| 18 | 🟡 Medium | **Explain the interdependence techniques: factor analysis, cluster analysis, multidimensional scaling and correspondence analysis.** | 4 techniques | p.10 | §4 | ⬜ |
| 19 | ⚠️ GAP | **Explain ACF and PACF and how the order of an ARIMA model is identified.** | ACF; PACF; Box-Pierce; Box-Ljung; AIC; BIC | p.23 (absent) | — **not in notes** | ⬜ |
| 20 | ⚠️ GAP | **Explain VAR and VECM models and the Holt–Winters method.** | VAR; VECM; Holt–Winters | p.18, p.24 (absent) | — **not in notes** | ⬜ |

---

---

## Formulas for Unit V

### 5.1 Multiple discriminant analysis — the discriminant equation

*Source: p.7 — printed explicitly*

$$F = B_0 + B_1X_1 + B_2X_2 + \cdots + B_pX_p + \varepsilon$$

| Symbol | Meaning (per the notes) |
|---|---|
| $F$ | A **latent variable** formed by the linear combination |
| $X_1, X_2, \dots, X_p$ | The $p$ **independent variables** |
| $\varepsilon$ | The **error term** |
| $B_0$ | **Intercept** (discriminant coefficient) |
| $B_1, B_2, \dots, B_p$ | The **discriminant coefficients** |

> **Purpose.** To determine **group membership** of samples from a group of predictors, by finding linear combinations that **maximize the differences** between the variables, sorting objects into their appropriate populations with **minimal error**.

---

### 5.2 Linear probability model

*Source: p.7 — printed explicitly*

$$\text{Died}_i = B_0 + B_1\,\text{age}_i + \varepsilon_i$$

| Symbol | Meaning |
|---|---|
| $\text{Died}_i$ | The **binary outcome** for individual $i$ — died or not |
| $B_0$ | Intercept |
| $B_1$ | Change in the **probability of death per additional year of age** |
| $\text{age}_i$ | Age of individual $i$ |
| $\varepsilon_i$ | Error term |

> **Interpretation given in the notes.** If $Y$ is an indicator or dummy variable, then $E[Y \mid X]$ is the **proportion of 1s given $X$**, which is interpreted as a **probability of $Y$ given $X$**. $\hat{\beta}_1$ is "the change in the probability of death for an additional year of age."

---

### 5.3 ARIMA notation

*Source: p.22*

$$\text{ARIMA}(p,\ d,\ q)$$

| Parameter | Meaning (per the notes) |
|---|---|
| $p$ | The number of **autoregressive lags** included in the model |
| $d$ | The **order of differencing** used to make the data stationary |
| $q$ | The number of **moving average lags** included in the model |

**The three components, described in the notes (p.22):**

| Component | Definition from the notes |
|---|---|
| **Autoregressive** | The relationship between the current dependent variable and **the dependent variable at lagged time periods** |
| **Integrated** | Transforming the data by **subtracting past values of a variable from the current values** of a variable, in order to make the data **stationary** |
| **Moving average** | The **dependency between the dependent variable and past values of a stochastic term** |

> [!warning] No equations
> ⚠️ **The notes give no AR, differencing, or MA equation** — only the prose definitions above and the $(p,d,q)$ notation. If an exam asks you to *write* the ARIMA model, that equation must come from elsewhere.

---

### 5.4 Box–Jenkins ARIMA procedure

*Source: p.23 — all five steps are present*

| Step | Action |
|---|---|
| 1 | **Transform data** so it meets the assumption of stationarity |
| 2 | **Identify initial proposals** for $p$, $d$ and $q$ |
| 3 | **Estimate the model** using the proposed $p$, $d$ and $q$ |
| 4 | **Evaluate the performance** of the proposed $p$, $d$ and $q$ |
| 5 | **Repeat steps 2–4** as needed to improve model fit |

**Transforming for stationarity (p.23) — three sub-steps:**
1. Perform **unit root tests** to confirm the stationarity of the time series data.
2. Take the **proper order of differencing** in the case that the raw data is not stationary.
3. **Retest for stationarity** after the data has been differenced.

**Identifying the order (p.23) — tools, named only:**

| Tool | What the notes say |
|---|---|
| **ACF** and **PACF** | "Patterns in the autocorrelation function (ACF) and the partial autocorrelation function (PACF)" |
| **Box–Pierce** and **Box–Ljung** tests | Of **joint significance** of autocorrelation coefficients |
| **AIC** (Akaike Information Criterion) and **BIC/SIC** (Bayesian / Schwarz criterion) | Model selection |

**Estimating the model (p.23) — methods, named only:**
- **Least squares** nonlinear and linear regression
- **Maximum likelihood** methods
- **Generalized method of moments**

---

### 5.5 The Durbin–Watson test — six steps

*Source: p.22 — all six steps are present and this is the most exam-ready sequence in Unit V*

| Step | Action |
|---|---|
| 1 | **Estimate the model** using ordinary least squares |
| 2 | **Predict the dependent variable** using the parameter estimates from step 1 |
| 3 | **Square and sum the residuals** |
| 4 | **Compute the residuals** by subtracting predicted dependent variables from the observed dependent variable |
| 5 | **Compute the difference** between the residual at each time period $t$ and the previous period $t-1$; **square the differences and find the sum** |
| 6 | **Compute the Durbin–Watson statistic** by dividing the sum from step 5 by the sum in step 4 |

> **What it tests:** the **null hypothesis of no first-order autocorrelation**, against the alternative that the error term in one period is **negatively or positively correlated** with the error term in the previous period.

> **Stated limitation (p.22):** "Upper and lower **critical values** for the Durbin–Watson statistic depend on the **number of independent variables**."
>
> ⚠️ The notes give **no formula and no decision rule** — see the Gap Register.

---

### 5.6 Weak (covariance) stationarity — the two conditions

*Source: p.20*

A series is weakly stationary when **both** hold:

1. It has the **same finite unconditional mean** and **finite unconditional variance** at **all time periods**.
2. Its **autocovariances are independent of time**.

---

### 5.7 Three-way contingency table dimensions

*Source: p.12*

$$X \in \{1, 2, \dots, I\}, \qquad Y \in \{1, 2, \dots, J\}, \qquad Z \in \{1, 2, \dots, K\}$$

If a triplet $(X, Y, Z)$ is collected for each individual in a sample of size $n$, the data can be summarized as a **three-dimensional table**.

| Symbol | Meaning |
|---|---|
| $I$ | Number of levels of $X$ |
| $J$ | Number of levels of $Y$ |
| $K$ | Number of levels of $Z$ |
| $n$ | Sample size |

**Three ways to display it as partial tables:**

| View | Count | Tables produced |
|---|---|---|
| 1 | $I$ | $Y \times Z$ tables, one for each level of $X$ |
| 2 | $J$ | $X \times Z$ tables, one for each level of $Y$ |
| 3 | $K$ | $X \times Y$ tables, one for each level of $Z$ |

*(Two-way tables are $I$ rows $\times$ $J$ columns, an $I\times J$ matrix.)*

---

### 5.8 Simple forecast methods

*Source: p.16 — described in words, no algebra*

| Method | Assumption (per the notes) |
|---|---|
| **Average** | A future event is best described by the **average of all past events** |
| **Moving average** | Predicts a new event as the **average over a predefined number of recent values** (not all past events) |
| **Naive** | The **next event will be equal to the most recent one** |

---

### 5.9 Cross-correlation vs cross-covariance

*Source: p.24 — the scaling contrast is the exam point*

| Function | Scaled? | Measures |
|---|---|---|
| **Cross-correlation function** | **Yes — values between −1 and 1** | How strongly two time series are related; how the relationship **changes across time** |
| **Cross-covariance function** | **No — unsealed** | The **direction and scale of co-movement** between two series |

---

### 5.10 Mahalanobis distance

*Source: p.26 — verbal definition only*

> "Mahalanobis distance is the **distance of a case from the centroid** of the remaining cases (centroid is the intersection of the variable means)."
>
> "The MD is tested using a **chi-squared ($\chi^2$) distribution**, with a conservative value of alpha (usually $p < .001$)."

⚠️ **No formula is given.** See the Gap Register.

---

---

## Formulas and content the notes do NOT give — Unit V

> [!danger] These are syllabus topics named in the PDF but never supported by it.
> Learn them from another source. The full cross-unit register is in [[Final-Revision-Checklist]].

| Missing formula / content | Where the notes fail | Why it matters |
|---|---|---|
| **Multiple regression equation** | p.7 is a definition; no equation | Unlike the discriminant equation, no formula is given |
| **Durbin–Watson statistic** | p.22 gives 6 steps but no formula | $d = \frac{\sum (e_t - e_{t-1})^2}{\sum e_t^2}$ |
| **Mahalanobis distance** | p.26 verbal only | $D^2 = (x-\bar{x})^\top S^{-1}(x-\bar{x})$ |
| **AR / differencing / MA equations** | p.22 prose only | Needed to *write* an ARIMA model |
| **Holt–Winters** | p.24 one sentence | Level, trend, seasonal components |
| **ACF / PACF definitions** | p.23 one bullet | $r_k$, $\phi_{kk}$ |

---

## Diagrams for Unit V

> Unit V carries the most diagrams because §5.1's five third-variable relationships are the single most exam-plausible cluster in the subject.

### D31 · The basic vocabulary — `flowchart LR`
*Unit V §2.1 · source p.1*
```
X (Predictor) ---"Statistical relationship - 1"---> Y (Response)
```

---

### D32 · The five third-variable relationships — overview — `flowchart TD`
*Unit V §2.2 · source p.1–5*

```
                    X --> Y   (baseline, relationship 1)
                    |
     +--------+-----+-----+--------+--------+
     |        |           |        |        |
  1 Covar.  2 Covar.   3 Spurious 4 Mediation 5 Moderation
   corr.    indep.    (confound)  (X->Z->Y)  (Z acts on
   with X   of X       temp         chain      the X->Y arrow)
```

---

### D33 · Relationship 1 — Covariate **correlated with** X — `flowchart LR`
*Unit V §2.3 · source p.2–3*
```
X ----> Y         Z ----> Y
 \             /
  \-----------/            X and Z are NOT independent
                            -> "marginal, unique effect of X on Y
                               after controlling for Z"
                            -> risk of MULTICOLLINEARITY
```
> **Worked example:** soil cores — lower altitudes (X) are more moist (Z) because water flows downhill; test X's unique effect on potassium levels.

---

### D34 · Relationship 2 — Covariate **independent of** X — `flowchart LR`
*Unit V §2.4 · source p.3–4*
```
X ----> Y         Z ----> Y
                            
X and Z are unrelated -> effects do NOT overlap
-> Z explains otherwise-unexplained variance in Y
-> X-Y relationship becomes MORE SIGNIFICANT
```
> **Worked example:** experimental manipulation (X) on response time (Y) becomes significant only after controlling for **finger dexterity** (Z). Test with **hierarchical regression**.

---

### D35 · Relationship 3 — Spurious relationship — `flowchart LR`
*Unit V §2.5 · source p.4*
```
      Z = CONFOUNDER
     /              \
    v                v
   X  ------------>  Y        (apparent X -> Y link)

X = ice-cream consumption     Y = shark attacks
Z = temperature   (hot months -> both rise)
"DO sharks like eating ice-cream laden people? No."
```
> ⚠️ Hard to distinguish from relationship 1 by testing alone — you must **entertain spuriousness as a possibility**.

---

### D36 · Relationship 4 — Mediation — `flowchart LR`
*Unit V §2.6 · source p.4–5*
```
X ------> Z ------> Y       (chain reaction)
 \_________________/
   DIRECT effect

TWO effects of X on Y:
  (a) INDIRECT effect of X on Y through Z
  (b) DIRECT effect of X on Y
```
> **Worked example:** stress (X) → depression (Y) mediated by increased stress hormones (Z). Test with a series of regression models, or path analysis.

---

### D37 · Relationship 5 — Moderation — `flowchart LR`
*Unit V §2.7 · source p.5*
```
X -------------> Y
        ^
        |
        Z = MODERATOR   (Z points AT the X->Y arrow, not on the path)

Test by including an INTERACTION TERM between X and Z.
X and Z MAY be correlated or not.
```
> **Worked example:** depression (X) → physical health (Y), moderated by **poverty status** (Z). Weak negative relationship among the non-poor; strong negative among the poor.

> [!warning] Mediation vs Moderation — the single most examined distinction in Unit V
> **Mediation** = Z sits **ON the causal path** (X → Z → Y). It explains *how* X affects Y.
> **Moderation** = Z points at the **arrow itself**, changing its *strength* depending on Z's value. It explains *when* X affects Y.

---

### D38 · Dependence vs Interdependence classification — `flowchart TD`
*Unit V §4.1 · source p.6–10*
```
MULTIVARIATE ANALYSIS TECHNIQUES
   |
   +-- Are the variables dependent on each other?
          |
     +----+-----+
     |          |
 DEPENDENCE  INTERDEPENDENCE
 (cause & effect) (structure of the dataset)
     |          |
  Multiple      Factor analysis
  regression    Cluster analysis
  Conjoint      Multidimensional scaling
  Discriminant  Correspondence analysis
  Linear prob. model
  MANOVA
  Canonical corr.
  Structural eq. modelling
```

---

### D39 · Partial tables — the three views — `flowchart TD`
*Unit V §8.3 · source p.12*
```
Three-way table (X x Y x Z)
   |
   +-- View 1: I tables of  Y x Z   (one per level of X)
   +-- View 2: J tables of  X x Z   (one per level of Y)
   +-- View 3: K tables of  X x Y   (one per level of Z)
```

---

### D40 · Longitudinal data — the p.13 worked example — `flowchart LR`
*Unit V §9.2 · source p.13 — **real data***

```
Student | 2001 2002 2003 2004 2005 2006 | Change
--------+------------------------------+-------
Ravi    |  339  350  362  366  381  390 |  +51
Rani    |  332  343  350  351  351  355 |  +23
Logu    |  360  380  400  420  430  438 |  +78
```
> **Primary advantage: longitudinal databases can measure change.**

---

### D41 · Time-series decomposition — `flowchart TD`
*Unit V §10.2 · source p.14*
```
   OBSERVED
      =  TREND  +  SEASONAL  +  IRREGULAR
   (long-term  (calendar-   (unsystematic
    direction)  related)     short-term)
```
> Unit III lists a fourth component, **CYCLE**, alongside seasonality — see D21. Both units cover this; Unit V is deeper.

---

### D42 · The two goals of forecasting — `flowchart LR`
*Unit V §10.8 · source p.15*
```
   GOAL 1: Identify PATTERNS that explain the behaviour
                      |
                      v
   GOAL 2: Use those PATTERNS to FORECAST new values
```

---

### D43 · Stationarity — the two conditions — `flowchart LR`
*Unit V §16.1 · source p.20*
```
   WEAK STATIONARITY (covariance stationarity)
     (1) Same finite unconditional MEAN and VARIANCE at ALL times
     (2) AUTOCOVARIANCES independent of time
   Anything that fails these = NONSTATIONARY
```

---

### D44 · What an ARIMA model is — `flowchart LR`
*Unit V §18.1 · source p.22*
```
   ARIMA(p, d, q)
      |
      +-- AR:  current value vs value at LAGGED periods
      +-- I :  differencing to achieve STATIONARITY
      +-- MA:  dependency on PAST VALUES OF A STOCHASTIC TERM
```
> **⚠️** No equations in the notes — structure only.

---

### D45 · The Box–Jenkins method — `flowchart TD`
*Unit V §18.3 · source p.23*
```
  1. TRANSFORM data to meet stationarity
                |
  2. IDENTIFY initial proposals for p, d, q
                |
  3. ESTIMATE the model
                |
  4. EVALUATE performance
                |
  5. REPEAT steps 2-4 to improve fit
                |
        (loops back to 2)  <---- cyclic
```
> Transform sub-steps: unit root tests → proper order of differencing → retest stationarity.

---

### D46 · The three data-cleaning phases — `flowchart LR`
*Unit V §23 · source p.27–28*
```
  SCREENING -------> DIAGNOSTIC ---------> TREATMENT
  detect &           determine the       correct / delete /
  distinguish       nature of the        keep unchanged
  anomalies         anomalies
  (5 types)         (4 outcomes)         (3 options)
```
| Phase | Count | Detail |
|---|---|---|
| Screening | 5 anomalous data types | lacking data, excessive data, outliers & inconsistencies, strange patterns/distributions, unexpected results |
| Diagnostic | 4 outcomes | erroneous, normal, true extreme, undecided |
| Treatment | 3 options | correct, delete, keep unchanged |

> "**Values that are physically or logically impossible are never left unchanged.**"

---

---

## Related files

> [!note] Where to go next
> [[00-Master-Index]] · [[01-Syllabus-Coverage-Matrix]] · [[Final-Revision-Checklist]] ·
> [[README]]
