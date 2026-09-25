---
title: "Business Analytics – Semester Exam Master Study Material"
course: "Business Analytics"
semester: "Semester 5"
type: "Exam Preparation"



format: "15-Mark + 2-Mark + Viva + Revision"
created: "2026-09-24"
---

# BUSINESS ANALYTICS – SEMESTER EXAM MASTER STUDY MATERIAL

> **How to use this file:** Start with §0 (strategy) → §1 (syllabus map) → study Unit III then Unit IV (§2) → memorise §6 (formulas) → practise §7 (numericals) → test with §4/§5/§11 → finish with §13 + §14 + §15.
> **Priority labels** (🔴 VERY HIGH / 🟠 HIGH / 🟡 MODERATE) mean *study priority, NOT a prediction* of what the university will ask.
> **Sources:** `UNIT III  NOTES .pdf` (24 pp., Business Forecasting) + `UNIT IV NOTES.pdf` (49 pp., HR & Supply Chain Analytics), plus the topic list in the course prompt. Terminology follows the source PDFs.

---

## 0. EXAM STRATEGY

### 0.1 Paper pattern assumption (read first)

> Not specified in the provided source material (no official pattern given). The structure below follows the harness brief: 15-mark long answers + 2-mark short answers + viva. Adjust if your faculty confirms a different pattern.

- **15-mark answers** = structure + diagram + formula/workflow + example + advantages/limitations + conclusion. Examiners reward headings, tables, labelled diagrams and keywords.
- **2-mark answers** = 3–5 lines, one definition + one keyword/example.
- **Numericals** = only Unit III forecasting accuracy + smoothing + Customer Economic Value, and Unit IV metric plug-ins. Always show Given → Formula → Steps → Answer → Interpretation (method marks matter).

### 0.2 General 15-mark writing pattern (memorise)

1. Introduction (2–3 lines) → 2. Definition (source wording) → 3. Need/Objectives → 4. Core concept → 5. Components/Types → 6. Working/Process (numbered steps) → 7. Algorithm/Procedure (if any) → 8. Formula (if any) → 9. Diagram (Mermaid practice → hand-drawn in exam) → 10. Example (retail/HR/supply chain) → 11. Advantages → 12. Limitations → 13. Applications → 14. Exam points → 15. Conclusion (1–2 lines).

> [!TIP]
> Use headings + bullets + one table + one diagram in every 15-mark answer. Never write one giant paragraph.

### 0.3 Time plan inside a 15-mark answer (~30–35 min)

| Block | Minutes |
|---|---|
| Intro + definition + objectives | 4 |
| Core concept + types + working | 10 |
| Formula/algorithm + diagram | 7 |
| Example + advantages + limitations + applications | 8 |
| Conclusion + underline keywords | 3 |

---

## 1. COMPLETE SYLLABUS MAP

### UNIT III – BUSINESS FORECASTING (source: UNIT III NOTES, 24 pp.)

```
Business Forecasting
├── 1. Introduction to Business Forecasting
│   ├── Three forecasting categories (qualitative/judgmental, statistical time-series, explanatory/causal)
│   ├── 1.1 Qualitative & Judgmental (manager opinion, jury of executive opinion, historical analogy, Delphi)
│   │   ├── 1.1.1 Delphi Method
│   │   └── Indicators & Indexes (Leading Economic Indicators, 10 components)
│   ├── 1.2 Statistical Forecasting – Time Series (At, t=1..T; random, trend, seasonal, cyclical)
│   │   ├── Stationary Time Series
│   │   ├── Trend / Seasonal Effects / Cyclical Effects (grocery, natural gas, Federal Funds Rates charts)
│   │   ├── 1.3 Moving Average + Error Metrics (MAD, MSE, RMSE, MAPE)
│   │   ├── 1.4 Exponential Smoothing (Simple; Double – level at, trend bt)
│   │   ├── Seasonality: Regression-based seasonal; Holt-Winters (no trend); Holt-Winters + trend (Additive vs Multiplicative; α, β, γ)
│   │   ├── Selecting Time-Series Models (XLMiner table)
│   │   ├── Regression Forecasting with Causal Variables (hospital equipment example)
│   │   └── Practice of Forecasting (judgmental adjustment, combining forecasts)
├── 2. Logic- & Data-Driven Models (Predictive modeling via logic or data)
│   ├── Logic-driven (inferences/postulations; restaurant Customer Economic Value V=(R×F×M)/D)
│   └── Data-driven (links without physical knowledge; hidden combos; sampling, regression, correlation, forecasting, simulation)
├── 3. Data Mining & Predictive Analysis Modelling
│   ├── Data Exploration & Reduction (Macy's Katherine/Julie/Erin/Alex segmentation)
│   ├── Classification (spam, fraud, loan risk, ad response)
│   ├── Association (Netflix, Amazon, supermarket coupons)
│   ├── Cause-and-effect modelling (Johnson Controls 91%, $13M per satisfaction point)
│   ├── 3.1–3.3 Predictive Modelling (collect→formulate→predict→validate; Top 5: Classification, Clustering, Forecast, Outliers, Time Series)
│   ├── 3.4 Predictive Algorithms (Random Forest, GLM Two Values, Gradient Boosted, K-Means, Prophet)
│   └── 3.5 Steps for Predictive Modelling (8 steps)
└── 4. Machine Learning for Predictive Analytics
    ├── Supervised ML (descriptive vs target features; mortgage OCCUPATION/AGE/LOAN-SALARY RATIO→OUTCOME)
    ├── Threshold models (ratio > 3; extended rules with AGE/OCCUPATION)
    ├── 4.1 How ML Works (noise, ill-posed problem, supermarket BBY/ALC/ORG→GRP; 6,561 models → 27; M2/M4/M5)
    └── Generalisation + Inductive Bias (restriction vs preference; linear regression+GD; ID3)
```

### UNIT IV – HR & SUPPLY CHAIN ANALYTICS (source: UNIT IV NOTES, 49 pp.)

```
HR & Supply Chain Analytics
├── 1. Human Resources & HR Analytics
│   ├── Analytics defined; What is HR Analytics (Mick Collins/SAP: revenue, expenses, risks, strategic plans)
│   ├── HR vs People vs Workforce Analytics
│   ├── Business value (employee experience, reskilling, ROI; retailer vs construction examples)
│   ├── Metrics (Revenue/employee, Offer acceptance, Training expense/efficiency, Voluntary/Involuntary turnover, Time to fill/hire, Absenteeism, Human capital risk)
│   ├── Data sources (Internal: HRIS 7 items; External: financial, org-specific, passive, historical – 2008 recession)
│   ├── Getting started (mindset; data scientists; start small/quick wins; legal clearance)
│   └── Solution features (7: business questions, ease of use, cloud, stats+ML/NLP, predictive, visualisation, SaaS)
├── 2. Human Resource Planning (forecast demand/supply; Strategic HRP)
│   └── 4 steps: Current HR Supply → Future HR Demand → Demand Forecast → Sourcing Strategy & Implementation
├── 3. Training & Development (+ Organisational Development)
│   ├── Training vs Development (6-row distinction)
│   ├── Importance (8) + Reasons (4)
│   ├── OD Integrated Approach (Behavioural / Structural / Technical)
│   └── 5 Training Best Practices
├── 4. Supply Chain Network (SCNet)
│   ├── What/How it works; Drivers; Outcomes/Benefits; Optimisation (as-is, what-if, metrics)
│   ├── Elements (Risk, Complex problem solving, Project mentoring)
│   ├── Orange-juice + Apple-juice examples (inbound/internal/external; upstream/downstream)
│   └── Flows: Material flow (farm→customer) vs Information flow (customer→upstream)
├── DDHR Planning & Recruitment (8-step data-driven HR: business plans → scope → primary metric → quantify → secondary → What → Why → Case for Change → implement/ROI)
├── 5. Demand Planning (aspects: portfolio, statistical, trade promotion; best practices; future: digital/ML)
├── 6. Inventory & Supply Management (empirical vs forecast strategies; ABC, Calendar, Replenishment, Reorder/JIT; 4 efficiency ways; Schneider/VW/RFID examples)
├── 7. Logistics (Logistics vs SCM; inbound/outbound; functions, challenges, values)
└── 8. Analytics Applications in HR & Supply Chain (9 apps: competency, recruitment channel, classification, attrition/NLP, personalising, capacity, PwC 52%, anomaly, predictive descriptive-vs-predictive; Why-good 5 reasons; 6 real cases: HP, Google, BestBuy, Amazon, Facebook, Nielsen)
```

> [!WARNING]
> Gaps honestly flagged: **Bullwhip Effect** (0 hits in Unit IV PDF), **Strategic/Tactical/Operational decision typology**, **supply-planning labelled workflow**, **hourly-employee demand calculation** (only a scope line), and **training-design titled steps** are NOT in the provided PDFs. Standard versions are given in §9/§13 clearly marked **External Enrichment**. Equation *images* in Unit III did not extract as text — standard mathematical forms are given and marked accordingly.

---

## 2. UNIT-WISE STUDY MATERIAL

# UNIT III – BUSINESS FORECASTING

## III.1 Syllabus (source-faithful)

Introduction to Business Forecasting and Predictive Analytics; Logic- and Data-Driven Models; Data Mining and Predictive Analysis Modelling; Machine Learning for Predictive Analytics. Plus: qualitative/judgmental forecasting, Delphi, indicators/indexes, time series (+stationary, trend, seasonal, cyclical), moving average, forecast accuracy (MAD, MSE, RMSE, MAPE), exponential smoothing (simple, double, Holt-Winters additive/multiplicative), regression/causal forecasting, practice of forecasting.

## III.2 Concept map — see §1 tree above.

## III.3–III.4 Detailed concepts (exam-ready)

### A. Three forecasting categories

- **Definition:** Choice of technique depends on time horizon + available information (source, p.1).
- **Categories:** (1) Qualitative & judgmental, (2) Statistical time-series, (3) Explanatory/causal. Tools named: Excel, XLMiner, linear regression.
- **Exam point:** Time-series → short-range; regression → popular for long-range (Practice of Forecasting, p.9).

### B. Qualitative & judgmental forecasting

- **Definition:** Relies on experience/intuition; needed when historical data unavailable or horizon is far (microprocessor example).
- **Uses:** incorporate nonquantitative info (regulations, competitor behaviour) into quantitative forecasts.
- **Methods spectrum:** manager's opinion → jury of executive opinion → historical analogy → Delphi (structured).
- **Keywords:** experience, intuition, no history, far future, nonquantitative adjustment.

### C. Delphi Method 🔴

- **Definition:** Judgmental approach using a panel of experts (identities kept confidential) responding to a sequence of questionnaires; anonymised opinions shared each round; experts revise; 2–3 rounds typical; converges opinion.
- **Purpose:** unbiased exchange; long-range trends/impacts.
- **Process:** Experts → Questionnaire → Anonymous responses → Edited feedback shared → Revised estimates → (repeat ≤3 rounds) → Consensus forecast.

```mermaid
flowchart TD
    A[Select expert panel - identities confidential] --> B[Round 1 questionnaire]
    B --> C[Collect anonymous responses]
    C --> D[Edit to preserve anonymity + share summary]
    D --> E{Convergence?}
    E -- No, rounds < 3 --> F[Experts revise estimates]
    F --> B
    E -- Yes --> G[Consensus forecast]
```

- **ASCII for exam:** `Experts → Q1 → Anon. replies → Feedback → Q2 (revise) → Q3 (revise) → Consensus`.
- **Advantages:** anonymity removes dominance bias; convergence; handles no-data futures.
- **Limitations:** slow, expert-selection bias, no statistical error measure.
- **Example:** forecasting next-generation microprocessor capability/timing.

### D. Indicators & Indexes

- **Definition:** Indicators = measures believed to influence the variable to forecast; monitoring them gives insight into future behaviour. Indexes combine indicators.
- **Example – Leading Economic Indicators (Dept. of Commerce → Conference Board, Business Cycle Indicators):** avg weekly hours (mfg); initial unemployment claims; new orders (consumer goods/materials); vendor performance (slower deliveries); new orders nondefence capital goods; building permits (private housing); S&P 500 stock prices; money supply; interest-rate spread; Univ. of Michigan consumer expectations.
- **Exam point:** Business Conditions Digest (>100 series, 7 areas; discontinued Mar 1990 → Survey of Current Business → sold Dec 1995).

### E. Time series fundamentals

- **Definition:** Stream of historical data (e.g., weekly sales); values At, t = 1…T. Assumes forces of recent past continue into near future → extrapolate.
- **Components (4):** random behaviour + trend + seasonal + cyclical.
- **Stationary:** relatively constant, only random behaviour; no trend/seasonal/cyclical.
- **Trend:** gradual upward/downward movement over time.
- **Seasonal:** repeats at fixed intervals (year/month/week/day). Examples: grocery weekend peaks; morning/late-afternoon daily peaks; natural-gas annual cycle.
- **Cyclical:** ups/downs over much longer frame (several years). Example: Federal Funds Rates chart.

```mermaid
flowchart TD
    TS[Time series At] --> R[Random]
    TS --> T[Trend - long slope]
    TS --> S[Seasonal - fixed repeat]
    TS --> C[Cyclical - multi-year waves]
```

- **How to draw in exam:** 4 small panels — flat noisy line (stationary); rising line (trend); repeating annual humps (seasonal, label Jan–Dec, e.g., gas usage); multi-year waves (cyclical, label years).

### F. Moving Average

- **Definition:** Smoothing method averaging random fluctuations to reveal underlying direction.
- **Use:** short-range; stationary-ish data.
- **Formula (External Enrichment – standard form; concept is source-derived):** k-period MA forecast `F(t+1) = (At + A(t-1) + … + A(t-k+1)) / k`. Different k → different forecasts.
- **Procedure:** choose k → average last k actuals → forecast next period → roll forward → compute errors.
- **Limitations:** lags trends; loses k−1 initial forecasts; poor with seasonality.

### G. Forecast accuracy – MAD, MSE, RMSE, MAPE 🔴

- **Purpose:** compare forecast vs actuals across models; pick best k / α.
- **n** = number of forecast values (not data points — no forecast for first k).
- **MAD:** mean |At − Ft|; robust, less affected by extremes.
- **MSE:** mean (At − Ft)²; most common; penalises large errors.
- **RMSE:** √MSE; same units as data (like SD vs variance) → practical comparisons.
- **MAPE:** mean (|At − Ft| / At) × 100%; scale-free → relative comparison across series.
- **Scale note (source):** MAD/MSE depend on scale (millions $ vs market-share proportions) — meaningful only comparing models on the SAME data. MAD preferred if extremes are rare meaningless events. No universal agreement on best measure.
- Full formulas + worked problem: §6 + §7.

### H. Simple Exponential Smoothing (SES) 🔴

- **Model:** `F(t+1) = α·At + (1−α)·Ft`, equivalently `F(t+1) = Ft + α·(At − Ft)`; α ∈ [0,1] smoothing constant. Init: F1 = F2 = A1 (source).
- **Two readings:** (1) weighted average of last forecast + last actual; (2) last forecast + fraction α of last error.
- **α meaning:** high α → responsive (weight to recent actual); low α → smooth/stable. Strictly between 0 and 1 → forecast reflects ALL past data with decreasing weights.
- **Needs:** only previous forecast + actual once α chosen.

### I. Double Exponential Smoothing (Holt's / trend)

- **Purpose:** data with trend (SES lags trend).
- **Estimates:** level `at` and trend `bt`, both smoothed. Level = weighted avg of observed At and predicted (a(t−1)+b(t−1)); trend = weighted avg of level-change (at − a(t−1)) and prior trend. Forecast m steps: `F(t+m) = at + m·bt`. (Equations were images in source; form is External Enrichment; description is source-derived.)
- **α:** weights observed vs predicted level; second constant weights trend update.

### J. Holt-Winters (seasonality) 🔴

- **When:** seasonality present. Regression-with-dummies alternative exists; XLMiner supports Holt-Winters (no-trend version lacks parameter optimisation — source note).
- **Three smoothers:** level, trend, seasonal with α, β, γ.
- **Additive:** stable seasonality amplitude. **Multiplicative:** amplitude grows/shrinks over time. **Rule:** chart the series first, then choose.
- **Trend+seasonality combo:** e.g., growing sales of a seasonal product.

### K. Selecting time-series models (XLMiner table — source)

| Series character | Approach in source |
|---|---|
| Stationary, no trend/seasonality | Moving average / Simple exponential smoothing |
| Trend, no seasonality | Double exponential smoothing |
| Seasonality, no trend | Holt-Winters seasonal (or regression with categorical dummies) |
| Trend + seasonality | Holt-Winters additive or multiplicative |

### L. Regression forecasting with causal variables

- **Definition:** Explanatory/causal (econometric) models identify factors explaining the forecast variable, usually via regression — beyond time itself (economic indexes, demographics).
- **Example:** hospital-equipment sales ← hospital capital spending + share of population >65.
- **Exam point:** most popular for LONG-range forecasting.

### M. Practice of forecasting

- Surveys: judgmental + quantitative both used; simple time-series → short/medium range; regression → long range; ~half of firms judgmentally adjust quantitative forecasts.
- Combining: start statistical → adjust for intangibles (promotions, disturbances, new products, one-time orders); or build independent judgmental + statistical → combine (average or subjective).
- Validation: always compare statistical vs judgmental to prove value-add. No universal best method — depends on trend/seasonality, data volume, horizon, forecaster skill. Quantitative may miss reversals; qualitative + indicators may catch them.

### N. Logic-driven vs Data-driven models 🔴 + Customer Economic Value

| Aspect | Logic-driven | Data-driven |
|---|---|---|
| Basis | inferences/postulations from sample space + conditions; needs business-functional understanding + logic + practice knowledge | links between inputs/outputs found from data WITHOUT clear physical knowledge; hidden/unobserved combos allowed |
| Variables | hand-picked, understood | any/many sources; not hand-picked |
| Role | often FIRST step to hypothesise relationships | follows to establish/quantify via data |
| Methods | reasoning, business research | sampling & estimation, regression, correlation, forecasting models, simulation |

- **CEV worked logic (source, both versions):** Restaurant: R=₹5000/visit, F=6/yr, M=40% → annual profit 5000×6×0.40=₹12,000. Defection D=30% → lifetime 1/0.3=3.33 yrs → lifetime value 12,000×3.33=₹39,960. US version: $50×6×0.40=$120/yr → $120/0.3=$400. **Model: V = (R × F × M) / D**, V=loyal-customer value, R=revenue/purchase, F=frequency/yr, M=margin, D=defection rate.

### O. Data mining (4 approaches + business cases)

1. **Exploration & Reduction:** group similar elements; segment customers. *Macy's:* Katherine (classic), Julie (neo-traditional edgy), Erin (contemporary brand-driven), Alex (fashion-only) + male versions. Also: successful-employee traits for hiring.
2. **Classification:** predict class of new element. *Spam filter* (subject/keywords → junk/not); fraud transaction; high-risk loan; ad responder.
3. **Association:** natural co-occurrence rules → recommendations. *Netflix* (movie taste), *Amazon* (past purchases), *supermarket loyalty cards* (coupons at checkout).
4. **Cause-and-effect:** drivers of performance (profit/satisfaction). *Johnson Controls:* 91% renewals from satisfied/very satisfied; +1 pt satisfaction = $13M renewals/yr (regression/correlation tools).

### P. Predictive modelling (workflow, Top 5, algorithms, 8 steps) 🔴

- **Definition:** statistical technique (data-mining/ML) using historical + current data to forecast likely futures; NOT one-and-done — validated/revised as data changes; assumes past+present project forward. Commercial name: predictive analytics. Overlaps ML; contrasted with causal modelling ("correlation ≠ causation"); detection-theory basis (P(outcome|inputs)); live scoring (mortgage/credit-card instant decisions); crime/suspect detection after the event.
- **Generic loop:** collect data → formulate model → predict → validate/revise with new data. Risk-model example (member + demographic/lifestyle → underwriting).
- **Top 5:** 1) Classification (fraud? yes/no); 2) Clustering (group by shared traits; credit-risk cohorts); 3) Forecast (numerical from history; lettuce order, call-handling capacity); 4) Outliers (abnormal points; $1,000 washer normal vs $1,000 designer clothes in new city = breach); 5) Time series (sequence over time; stroke admissions last 4 months → next week/month).
- **Algorithms:** Random Forest (unrelated trees; classification+regression); GLM for Two Values (best-fit, tipping points, categorical predictors); Gradient Boosted (sequential related trees correcting prior; rankings/search); K-Means (fast similarity grouping; 1M+ personalised offers); Prophet (time-series capacity/inventory/quotas; flexible heuristics).
- **8 steps:** 1 clean (outliers, missing) → 2 choose parametric/nonparametric → 3 preprocess → 4 train subset → 5 train/estimate → 6 goodness-of-fit → 7 validate on unseen data → 8 deploy if satisfied.

```mermaid
flowchart LR
    A[Collect historical + current data] --> B[Clean + preprocess]
    B --> C[Train model on subset]
    C --> D[Test goodness-of-fit]
    D --> E[Validate on unseen data]
    E --> F{Performance OK?}
    F -- No --> B
    F -- Yes --> G[Deploy + live scoring + revise regularly]
```

### Q. Machine Learning for predictive analytics 🔴

- **Definition:** automated pattern extraction; supervised ML learns descriptive→target mapping from historical instances, then predicts new instances (two steps: learn, predict).
- **Mortgage table (1.1):** descriptives OCCUPATION (professional/industrial), AGE, LOAN-SALARY RATIO; target OUTCOME (default/repay). Toy rule: `if ratio > 3 → default else repay` — consistent (zero training errors) → lend accordingly.
- **Extended table:** + AMOUNT, SALARY, PROPERTY (farm/house/apartment), TYPE (ftp/stb). Old rule breaks; consistent rule exists but hard to find manually:
  `if ratio<1.5 → repay; elif ratio>4 → default; elif AGE<40 & OCCUPATION=industrial → default; else repay`. → ML needed at scale.
- **4.1 How ML works:** search model space for best generaliser. Consistency alone fails because (1) noise → consistent-with-noise models err; (2) ill-posed: sample ≪ possible instances.
- **Supermarket demo (1.3):** BBY/ALC/ORG (yes/no) → GRP (single/couple/family). 2³=8 input combos × 3 targets → 3⁸=6,561 possible models. Training data kills inconsistent ones but 3 unseen combos remain → 3³=27 consistent models (M2/M4/M5 disagree: new basket {baby food+alcohol+organic} → single vs family vs couple). Memorising ≠ learning.
- **Goal:** generalise to unseen queries. Each algorithm = different selection criterion = different **inductive bias** (assumptions). **Restriction bias** (which models considered; e.g., only linear; only trees with single-feature checks) vs **preference bias** (which preferred; e.g., gradient-descent order; shallower trees — ID3). Without bias, no learning beyond lookup.

---

# UNIT IV – HR & SUPPLY CHAIN ANALYTICS

## IV.1 Syllabus (source-faithful)

HR/HRM; HR Analytics (value, metrics, data sources, getting started, solution features); HR vs People vs Workforce; HR Planning (4 steps); Training & Development (+OD, best practices); Supply Chain Network (flows, examples); DDHR Planning & Recruitment; Demand Planning; Inventory & Supply Management; Logistics; Analytics Applications in HR & Supply Chain (+ predictive analytics, 6 real cases).

## IV.2–IV.4 Detailed concepts (exam-ready)

### A. Human Resources + What is HR Analytics 🔴

- **Analytics:** interpreting data patterns to aid decisions + performance.
- **HR Analytics:** measuring impact of HR metrics (time-to-hire, retention) on business performance.
- **Collins (SAP SuccessFactors, via HR Technologist) — memorise:** "methodology for creating insights on how investments in human capital assets contribute to (a) generating revenue, (b) minimising expenses, (c) mitigating risks, (d) executing strategic plans — by applying statistical methods to integrated HR, talent, financial and operational data."
- **HR vs People vs Workforce:** HR = HR-function metrics for HR (time-to-hire, training expense/employee, time-to-promotion); People = broader synonym, any people incl. customers; Workforce = all workers (on-site, remote, gig, freelance, consultants). Overlap (e.g., productivity) → used interchangeably; same goal: retention + experience.
- **Business value:** consumer experience → employee experience; reskilling measurement for new revenue models; granularity → ROI of talent decisions. *Retailer:* store revenue/costs + customer experience. *Construction:* safety + contingent-labour costs.

### B. HR metrics (10 + HRIS list) 🔴 — formulas in §6

Revenue/employee; Offer acceptance (>85% good); Training expense/employee; Training efficiency (performance/test scores/promotions post-training); Voluntary turnover (experience gaps); Involuntary turnover (hire quality); Time to fill (advertise→hire); Time to hire (approach→accept); Absenteeism; Human capital risk (missing skills, leadership bench, flight risk: manager/compensation/succession).
**HRIS internal:** tenure, compensation, training records, appraisals, reporting structure, HiPo lists, disciplinary data (often scattered/unreliable → data scientist buckets). **C-suite framing:** don't report raw quits; report strategic-role quits, tenure, cause, replacement cost, profit impact.

### C. Data sources

- **Internal:** HRIS (above). **External:** financial benchmarks; org-specific (retail vs construction); passive/ambient; **historical** (2008 recession → gig economy → predicts turnover reactions).

### D. Getting started + solution features

- **4 moves:** collective mindset (C-suite + team, small reports); data scientists (validate models, coach "story behind science"); start small/quick wins; legal clearance (privacy/anonymity, consent, purpose notice, IT/third-party security, vendor location/law).
- **7 features:** answers C-suite questions (granular + unified); usable by non-scientists; cloud (autonomy, no heavy IT); stats + ML/NLP; predictive (Collins termination-rate quote); visualisation; SaaS subscription.

### E. Human Resource Planning (HRP) 🔴

- **Definition:** forecasting future HR requirements + utilising existing capacity; demand-supply economics for people; right people, right numbers, right time/place; precedes recruitment; → Strategic HRP.
- **4 steps:** 1) Current Supply (numbers, skills, competencies, qualifications, experience, age, tenure, ratings, grades, comp/benefits + manager interviews); 2) Future Demand (known: attrition, layoffs, vacancies, retirements, promotions, transfers; unknown: competition, resignations, abrupt moves); 3) Demand Forecast (supply vs demand vs long-run strategy); 4) Sourcing & Implementation (communication, relocation, acquisition, outsourcing, training/coaching, policy revision + legal compliance + manager buy-in).

```mermaid
flowchart LR
    A[Current Supply audit] --> B[Future Demand analysis]
    B --> C[Demand Forecast vs strategy]
    C --> D[Gap]
    D --> E[Sourcing Strategy + Implementation]
```

### F. Training & Development (+OD) 🔴

- **Training:** educational process sharpening skills/concepts/attitudes; know present → future abilities; lasting impact. **Development** (vs table §9). **OD:** building capacity to achieve/sustain a desired state benefiting org/community/world.
- **Importance (8, source):** optimism; low turnover; accuracy/speed;schronised output; growth; better management; freedom to learn; valid feedback.
- **Reasons (4):** technology pace; quality competition; safety/smooth functioning; vacancies via promotion/transfer/demotion.
- **OD 3 strategies:** Behavioural (learning→behaviour→performance); Structural (realign structure/chart, flatten, self-directed teams); Technical (process/tech continuous improvement). Concurrent, one may dominate.
- **5 best practices:** strategy-driven alignment; success criteria + ROI + timeframes; supported by systems/structures/values; multi-channel delivery (classroom, role-play, on-job, e-learning); learning-by-doing + shared accountability (doing→reflecting→learning).

### G. Supply Chain Network 🔴

- **SCNet:** movement of materials + information; assesses programs/policies; documents interactions, tracks improvements, sets long-term goals; quantitative input to strategy (plants, capacity, pricing, DCs, suppliers, inventory, service).
- **Chain vs Network (Harland et al. 2001):** chain = sequential links; network = cross-linked two-way exchanges.
- **Drivers:** demand patterns, supply capabilities, costs, constraints, service goals. **Optimisation loop:** as-is cost base → what-if scenarios → gap check → deep analysis → goals + metrics → adopt plan.
- **Orange juice:** inbound (groves, oil field→bottles, plantation→paper→labels) → internal (juice plant, bottling) → external (distribution→customer). **Apple juice:** farm→production→end users (material flow); upstream/downstream web (information + materials).
- **Flows:** Material = raw (wool/trees/coal) → finished (TVs/radios/computers) → customer. Information = customer demand → upstream. Partnerships need trust; sharing forecasts cuts supplier overproduction → better prices.
- **Exam examples:** VW dual-regional sourcing (China↔Europe, pandemic switch); Schneider 12,000→5,000 suppliers; 44% over-reliant on some countries; <40% digital/advanced analytics; RFID condition tracking.

### H. DDHR Planning & Recruitment (8 steps) 🟠

Read business/corporate + LoB plans (qual + quant) → Scope first project (objectives, capabilities, gaps e.g. missing Sales-Closing course, risks; align LoB) → Primary metric (e.g., "Decrease first-year Top-Performer turnover in Sales"; nail nuances) → Quantify (23% = 17/77 in 2019; slice by dims) → Secondary metrics (demographics, location, manager, manager-training attendance, channel, onboarding/engagement) → What (anomalies/hotspots) → Why (focus groups, 1-on-1s, surveys, water-cooler) → Case for Change (10–15 slides: summary, context, facts, opportunity, solution+targets, ROI, plan, resources, recommendation, next steps) → Implement + bank ROI (New Value − Cost = Net; ROI = Net/Cost×100; Cost = days × loaded daily rate).

### I. Demand Planning 🟠

- **Definition:** forecasting product demand to balance availability vs surplus.
- **Aspects:** product portfolio; statistical forecasting (history + seasonality); trade promotions.
- **Best practice:** prep data → initial forecast → add market intelligence → reconcile bottom-up vs top-down (sales goals/finance) → refine → monitor with real-time analytics (pilot on historical/descriptive base; dedicated team cuts bias).
- **Future:** digital, ML real-time updates, lean-agile, connected in-moment decisions.

### J. Inventory & Supply Management 🟠

- **Definitions:** Inventory mgmt = stock control (quantities/frequency; storage-vs-delivery compromise; tracked qty/location/condition). Supply = keeps chain moving (raw→distribution→POS). Warehouse = location-specific subset.
- **Strategies:** empirical (rule-of-thumb) vs forecast-based (seasonality-aware).
- **Why optimise:** overstock (dead stock, holding cost) vs stockout (lost sales).
- **4 methods (source details 4 of "7"):** ABC (A 10–20% items=80% revenue; B 30–40%=15%; C 50%=5%); Calendar (scheduled reviews, negotiate); Replenishment (trigger levels); Reorder-point/JIT.
- **4 efficiency ways:** alternate suppliers + safety stocks; re-evaluate sourcing (near-shore); tech/digital (AI: turnover, margin, fill rate, visibility); de-silo collaboration.

### K. Logistics (vs SCM) 🟠

- **Logistics:** integrates movement of goods/services/information/capital from sourcing → consumer; right product/quality/time/place/price. Inbound (procurement, handling, storage, transport) + Outbound (collect, maintain, distribute) + warehousing, packing, fulfilment, stock control, demand-supply balance.
- **SCM:** interconnected multi-org activities transforming raw→finished→user (suppliers, manufacturers, wholesalers, retailers, consumers): integration, sourcing, procurement, production, testing, logistics, service, measurement; customer-centric.
- **Differences (source):** logistics = flow/storage in+outside ONE firm, goal satisfaction; SCM = integration across firms, goal competitive advantage; SCM newer, logistics is one SCM activity.

### L. Analytics applications (9) + predictive deep-dive + 6 cases 🔴

1. Competency acquisition (reskilling ROI); 2. Recruitment channel (return/employee, human-capital value-added); 3. Classification (screening); 4. Attrition/NLP (flight risk); 5. Personalising (learning); 6. Capacity (workforce supply); 7. Improving (PwC 52% — retrospective→forward-looking); 8. Anomaly (outliers); 9. Predictive (descriptive = what happened: turnover rates; predictive = what will happen: leave-in-12-months model; pipeline: collect→clean→model→decide).
- **Why good (5):** decisions, risk, productivity, disaster-avoidance, better outcomes.
- **Cases:** HP Project Insight (quit-in-6-months model + warning emails; 20%→<10%/month 2009–11); Google Prediction Engine (history/education/skills/personality; 100k+ hires since 2007; ~30% stay >2 yrs problem); BestBuy (surveys → personalised videos + free shipping; +$50M order value since 2010); Amazon recommendations (Kindle/books/movies); Facebook hiring (>1B users, brand posts, resume calls); Nielsen ($1/viewer; TV+online metering → show-success model → ad buying).

---

## 3. POTENTIAL 15-MARK QUESTIONS

> Priority ≠ prediction. Blueprint codes: I=Intro, D=Definition, O=Objectives, C=Core, T=Types, W=Working, A=Algorithm, F=Formula, G=Diagram, E=Example, Ad=Advantages, Li=Limitations, Ap=Applications, K=Keywords, L=Conclusion.

### UNIT III

**Q1. Explain forecast accuracy measures (MAD, MSE, RMSE, MAPE) with formulas and guidance on choosing among them. 🔴 VERY HIGH**
Why: numerical + theory; explicitly detailed in source; examiner favourite. Blueprint: I,D,O,C(MAD/MSE/RMSE/MAPE),F+G(error table),W(steps),E(worked mini-problem §7),Ad/Li(scale note),Ap,L. Keywords: error metrics, absolute, square, penalise, scale-free, robust, same-units. Diagram: error-computation flowchart. Length: ~4 pages with table + calculation.

**Q2. Explain Simple and Double Exponential Smoothing (models, α, initialisation, level/trend). 🔴 VERY HIGH**
Why: core smoothing theory + formulas. Blueprint: I,D,O,C(SES equation + two readings),F+T(DES level/trend),W(init F1=F2=A1),G(weight-decay sketch),E(numerical §7),Ad/Li(lag, trend handling),Ap,L. Keywords: smoothing constant, weighted average, forecast error fraction, level at, trend bt.

**Q3. Explain Holt-Winters forecasting: additive vs multiplicative models, parameters and selection. 🔴 VERY HIGH**
Why: only seasonal-trend method detailed; diagram + selection rule. Blueprint: I,D,O,C(level/trend/seasonal; α β γ),T(additive stable vs multiplicative changing amplitude),W(chart-first rule),F(model equations),G(seasonal decomposition sketch),E(seasonal product sales),Ad/Li(XLMiner no-optimisation note),Ap,L.

**Q4. Describe time-series components (stationary, trend, seasonal, cyclical) with diagrams. 🔴 VERY HIGH**
Why: foundation of Unit III; 4 diagrams. Blueprint: I,D,C(each component),G(4 panels),E(grocery/gas/funds rates),Ad/Li(assumption past→future),Ap,L.

**Q5. Explain the Delphi Method (process, anonymity, rounds, uses). 🟠 HIGH**
Why: only structured judgmental method fully specified. Blueprint: I,D,O,C(panel+confidentiality),W(rounds ≤3),G(flowchart),E(microprocessor),Ad/Li,L.

**Q6. Logic-driven vs Data-driven models + Customer Economic Value derivation. 🟠 HIGH**
Why: comparison table + derivation with numbers. Blueprint: I,D,C(each),T(table),F(V=(R×F×M)/D),W(derivation steps),E(restaurant ₹ + $),Ap,L.

**Q7. Explain data-mining approaches (exploration, classification, association, cause-effect) with business examples. 🟠 HIGH**
Why: 4-part answer with named cases. Blueprint: I,D,C(each of 4),E(Macy's/spam/Netflix/J&J-Controls $13M),Ad/Li,Ap,L.

**Q8. Describe predictive modelling: workflow, five model types, algorithms and steps. 🟠 HIGH**
Why: long synthesis topic. Blueprint: I,D,C(loop),T(Top-5),A(8 steps + 5 algorithms),G(workflow),E(fraud/lettuce/stroke),Ad/Li(revise regularly),Ap,L.

**Q9. How does machine learning work for predictive analytics? (supervised learning, ill-posed problem, generalisation, inductive bias.) 🟠 HIGH**
Why: conceptual depth (mortgage + supermarket demos). Blueprint: I,D,C(learn→predict),E(mortgage rules; BBY/ALC/ORG 6,561→27),C(noise, ill-posed, generalisation),T(restriction vs preference bias),Ap,L.

**Q10. Regression/causal forecasting + practice of forecasting (combining, adjusting). 🟡 MODERATE**
Blueprint: I,D,C(econometric vars; hospital example),W(adjust/combine/validate),Ad/Li,L.

### UNIT IV

**Q11. What is HR Analytics? Explain business value, metrics, data sources, implementation and solution features. 🔴 VERY HIGH**
Blueprint: I,D(Collins quote),O(4 outcomes),C(value + retailer/construction),T(10 metrics table),W(4 getting-started + 7 features),G(HR analytics pipeline),E(reskilling),Ad/Li(legal/privacy, scattered HRIS),Ap,L.

**Q12. Explain Human Resource Planning: definition and the four-step process. 🔴 VERY HIGH**
Blueprint: I,D,O,C(supply/demand economics),W(4 steps detail + known/unknown variables),G(flow),E(expansion hiring),Ad/Li,L.

**Q13. Explain Training & Development: concepts, Training vs Development, OD approach, best practices. 🟠 HIGH**
Blueprint: I,D,C(training/OD),T(6-row table + 3 OD strategies),W(5 best practices),E(sales-closing gap),Ad/Li,L.

**Q14. Describe the Supply Chain Network: elements, material/information flows and examples. 🔴 VERY HIGH**
Blueprint: I,D,C(SCNet + chain-vs-network),T(flows table),W(optimisation loop),G(orange/apple juice diagrams),E(VW/Schneider/RFID),Ad/Li,L.

**Q15. Explain Demand Planning / Inventory & Supply Management / Logistics (any one as 15-mark). 🟠 HIGH**
Blueprint per topic: I,D,O,C,W(best-practice/methods),F(ABC splits; ROI where relevant),G,E,L.

**Q16. Explain analytics applications in HR & Supply Chain with real-life cases (HP, Google, BestBuy, Amazon). 🔴 VERY HIGH**
Blueprint: I,D,C(9 apps),W(descriptive→predictive pipeline),E(4 cases with numbers),Ad/Li(5 why-good),L.

### Full exam-ready answers (condensed master set)

The six answers below are written to be copied as answer skeletons. (All facts source-derived; formula *forms* marked where equations were images.)

**[15-MARK] Q1 — Forecast accuracy (MAD/MSE/RMSE/MAPE).** 1) Intro: forecasts need scoring to choose k/α. 2) Definition: error = At−Ft; n = #forecasts. 3) Need: model selection, tuning. 4) Core: MAD robust mean-absolute; MSE penalises big errors (most common); RMSE = √MSE, same units; MAPE scale-free %. 5) Formulas (§6). 6) Procedure: forecast → tabulate errors → average. 7) Diagram: error flowchart (§8). 8) Example: §7 mini-table, MAPE ≈ 6.9%. 9) Advantages: MAD robust; MSE sensitive; RMSE interpretable; MAPE comparable. 10) Limitations: MAD/MSE scale-bound (millions vs proportions); MAPE fails at At=0. 11) Applications: pick k, α, additive vs multiplicative. 12) Points: MAD if extremes meaningless; no universal best. 13) Conclusion.

**[15-MARK] Q3 — Holt-Winters.** 1) Intro: seasonality breaks MA/SES. 2) Definition: triple smoothing (level, trend, seasonal; α,β,γ). 3) Need: seasonal products, capacity. 4) Components + equations (§6). 5) Types: additive (stable amplitude) vs multiplicative (changing amplitude) + chart-first rule. 6) Process: plot → choose → smooth → forecast. 7) Diagram: decomposition sketch. 8) Example: growing seasonal sales. 9) Advantages: trend+seasonality together. 10) Limitations: needs history; XLMiner no-trend version can't optimise (source). 11) Applications: retail, energy, staffing. 12) Conclusion.

**[15-MARK] Q4 — Time-series components.** Intro → definitions (series At; past→future assumption) → stationary (constant+noise) → trend (slope) → seasonal (fixed repeat; grocery/gas) → cyclical (multi-year; funds rates) → 4-panel diagram → business uses → limitation (breaks on regime change; qualitative+indicators catch reversals) → conclusion.

**[15-MARK] Q11 — HR Analytics.** Intro (people decisions → data) → Collins definition (4 outcomes) → HR/People/Workforce distinction → value (experience, reskilling, retailer vs construction) → 10-metric table (§9) → internal/external sources (HRIS 7; 2008 history) → 4 start-up moves + legal → 7 solution features → pipeline diagram → advantages/limitations → conclusion.

**[15-MARK] Q14 — Supply Chain Network.** Intro → SCNet definition → chain vs network (Harland) → elements/drivers/optimisation loop → material vs information flows + orange/apple juice walk-through (draw!) → coordination/trust + forecast sharing → VW/Schneider/RFID evidence → benefits/limits → conclusion.

**[15-MARK] Q16 — Analytics applications + cases.** Intro → 9 applications (one line each) → descriptive vs predictive pipeline → HP (20%→<10%) + Google (100k hires) + BestBuy (+$50M) + Amazon/Nielsen sketches → 5 why-good reasons → limits (privacy, data quality) → conclusion.

---

## 4. IMPORTANT 2-MARK QUESTIONS (with answers)

**Unit III**
1. Three forecasting categories? — Qualitative/judgmental, statistical time-series, explanatory/causal.
2. Delphi in one line? — Confidential expert panel, sequential questionnaires, ≤3 rounds, converge.
3. Indicator vs index? — Indicator influences the target; index combines indicators.
4. Name 4 Leading-Indicator components. — Any 4 of §2-D list (e.g., building permits, S&P 500, money supply, claims).
5. Time series? — Historical stream At, t=1…T; extrapolate past→future.
6. Stationary series? — Constant + random only; no trend/seasonal/cyclical.
7. Trend / seasonal / cyclical in 5 words each? — Gradual slope / fixed-interval repeat / multi-year waves.
8. MAD? — Mean |At−Ft|; robust to extremes.
9. MSE? — Mean squared error; penalises large errors; most common.
10. RMSE? — √MSE; same units as data.
11. MAPE? — Mean |error|/actual; scale-free %.
12. n in error formulas? — #forecast values, not data points.
13. SES equation? — F(t+1)=αAt+(1−α)Ft = Ft+α(At−Ft).
14. α meaning? — 0–1; high = responsive, low = smooth.
15. SES initialisation? — F1=F2=A1.
16. Double smoothing tracks? — Level at + trend bt.
17. Additive vs multiplicative? — Stable vs changing seasonal amplitude.
18. Holt-Winters parameters? — α level, β trend, γ seasonal.
19. Chart-first rule? — Plot series, then pick additive/multiplicative.
20. Causal model example? — Hospital-equipment sales ← capital spending + over-65 share.
21. CEV formula? — V=(R×F×M)/D.
22. Lifetime from D? — 1/D (0.3 → 3.33 yrs).
23. Logic vs data-driven (1 line)? — Postulated relations vs relations discovered from data.
24. Macy's segments? — Katherine, Julie, Erin, Alex.
25. Classification example? — Spam filter / fraud / loan risk.
26. Association example? — Netflix/Amazon recommendations; checkout coupons.
27. J&J Controls finding? — 91% renewals satisfied; +1 pt = $13M.
28. Predictive loop? — Collect→formulate→predict→validate/revise.
29. Top-5 models? — Classification, clustering, forecast, outliers, time series.
30. K-Means / Prophet use? — Similarity grouping / time-series capacity planning.
31. 8-step modelling (short)? — Clean→choose→preprocess→train-split→train→fit-test→validate→deploy.
32. Supervised ML? — Learn descriptive→target map from history; predict new cases.
33. Toy mortgage rule? — Ratio>3 → default else repay.
34. Ill-posed? — Sample ≪ possibilities; many models fit (27 remain).
35. Generalisation? — Correct on unseen queries.
36. Restriction vs preference bias? — Which models considered vs which preferred (ID3 shallow trees).

**Unit IV**
37. HR Analytics (Collins)? — Insight methodology on human-capital investment → revenue, expenses, risk, strategy.
38. HR vs People vs Workforce? — HR-function metrics / any people incl. customers / all worker types.
39. Revenue/employee? — Revenue ÷ employees.
40. Offer acceptance? — Accepted ÷ offered; >85% good.
41. Training expense/employee? — Training cost ÷ trainees.
42. Voluntary vs involuntary? — Quit ÷ headcount vs terminated ÷ headcount.
43. Time to fill vs hire? — Advertise→hire vs approach→accept.
44. Absenteeism? — Days missed ÷ scheduled days.
45. Human capital risk? — Missing skills/bench/flight-risk/succession gaps.
46. HRIS 3 items? — Any 3: tenure, compensation, appraisals, HiPo, etc.
47. External data 2 types? — Financial benchmarks; historical (2008 recession).
48. 4 getting-started moves? — Mindset, data scientists, quick wins, legal clearance.
49. HRP? — Forecast future needs + use existing capacity; right people/time/place.
50. HRP 4 steps? — Supply → demand → forecast → sourcing/implement.
51. Training vs Development (1 each)? — Operatives/short/present vs executives/continuous/future.
52. OD 3 strategies? — Behavioural, structural, technical.
53. Material vs information flow? — Goods downstream vs demand signals upstream.
54. Chain vs network? — Sequential links vs cross-linked two-way (Harland).
55. Orange-juice 3 legs? — Inbound, internal, external logistics.
56. Demand planning? — Forecast demand to balance stock vs surplus.
57. ABC splits? — A 10–20%→80%, B 30–40%→15%, C 50%→5%.
58. Inbound vs outbound? — Sourcing-side vs customer-side movement.
59. Logistics vs SCM aim? — Satisfaction vs competitive advantage.
60. DDHR primary-metric example? — Cut first-year top-performer Sales turnover (23%, 17/77).
61. DDHR ROI? — (New Value−Cost)/Cost×100.
62. HP case result? — Quit-model emails; 20%→<10%/month.
63. Google case? — Success prediction; 100k+ hires since 2007.
64. BestBuy result? — Personalised recovery; +$50M order value.
65. Nielsen model? — $1/viewer; predicts show success → ad buying.

---

## 5. IMPORTANT DEFINITIONS (one-line exam versions)

Forecasting; judgmental; Delphi; indicator/index; time series; stationary; trend; seasonal; cyclical; moving average; MAD/MSE/RMSE/MAPE; SES/α; level/trend; additive/multiplicative; causal model; logic-/data-driven; CEV; data mining; exploration; classification; association; cause-effect; predictive modelling/model/analytics; supervised ML; descriptive/target feature; training instance; generalisation; inductive/restriction/preference bias; HRM; HR analytics; people/workforce analytics; HRP/strategic HRP; training/development/OD; SCNet; chain vs network; material/information flow; demand/inventory/supply/warehouse management; logistics/SCM; descriptive vs predictive analytics — **all defined in §2; memorise from there.**

---

## 6. FORMULA SHEET

> Forms below are standard mathematics for source-named methods. Equations were figures in the PDF (didn't extract as text) — treat the *names/uses* as source-derived and the *notation* as External Enrichment.

| # | Formula | Variables | When to use | Mini-example |
|---|---|---|---|---|
| 1 | MA: F(t+1)=Σ(last k actuals)/k | k=window | stationary, short-range | k=3 of 120,140,160 → 140 |
| 2 | et=At−Ft | A actual, F forecast | every accuracy calc | 160−140=20 |
| 3 | MAD=Σ\|et\|/n | n=#forecasts | robust comparison | \|20\|+\|10\| /2=15 |
| 4 | MSE=Σet²/n | — | standard, punish big errors | (400+100)/2=250 |
| 5 | RMSE=√MSE | — | report in data units | √250≈15.8 |
| 6 | MAPE=Σ(\|et\|/At)×100/n | — | cross-series compare | §7 → ≈6.9% |
| 7 | SES: F(t+1)=αAt+(1−α)Ft; init F1=F2=A1 | α∈[0,1] | stationary short-range | §7 → 148 |
| 8 | Holt DES: level+trend smooth; F(t+m)=at+m·bt | at level, bt trend | trending data | level 150 trend 5 → +2 =160 |
| 9 | HW additive: stable seasonality; multiplicative: changing amplitude; smoothers α,β,γ | — | seasonal ± trend | pick after plotting |
| 10 | Regression: Y=β0+ΣβiXi+ε | Xi causal vars | causal/long-range | sales ← spending + age-share |
| 11 | CEV: V=(R×F×M)/D; lifetime=1/D | R,F,M,D §2-N | customer value logic | $50×6×.4/.3=$400 |
| 12 | Revenue/emp=Revenue÷HC | HC headcount | efficiency | $10M÷200=$50k |
| 13 | Offer acceptance=Accepted÷Offers | formal offers | hiring health | 34/40=85% |
| 14 | Training/emp=Cost÷Trainees | — | spend intensity | $20k÷50=$400 |
| 15 | Vol/Invol turnover=Leavers÷HC | voluntary/invol. | attrition quality | 12÷200=6% |
| 16 | Time to fill/hire (days) | advertise→hire / approach→accept | bottleneck find | 45d / 20d |
| 17 | Absenteeism=Missed÷Scheduled | days | health/happiness | 60÷5000=1.2% |
| 18 | DDHR ROI=(New−Cost)÷Cost×100; Cost=days×rate | — | business case | (50k−10k)/10k=400% |
| 19 | ABC: A 10–20%→80%; B 30–40%→15%; C 50%→5% | SKUs vs revenue | focus control | audit A weekly |

---

## 7. NUMERICAL PROBLEM PREPARATION

### P1. Moving average + MAD/MSE/RMSE/MAPE (Practice Problem – Created for Revision)

- **Given:** Actual demand wk1–6: 120, 140, 160, 150, 170, 180. k=3. Forecast wk4–7.
- **Formula:** §6 #1–6.
- **Steps:** F4=(120+140+160)/3=140; F5=(140+160+150)/3=150; F6=(150+160… wait recompute: (160+150+170)/3=160; F7=(150+170+180)/3≈166.7. Errors: wk4 150−140=10; wk5 170−150=20; wk6 180−160=20.
- **Answer:** MAD=(10+20+20)/3≈16.7; MSE=(100+400+400)/3=300; RMSE≈17.3; MAPE=(10/150+20/170+20/180)/3×100≈(6.67+11.76+11.11)/3≈9.8%.
- **Interpretation:** ~10% average miss; compare vs k=4 or SES α to choose.
- **Mistakes:** using n=6 instead of 3; forgetting first k have no forecast; MAPE without ×100; RMSE≠MSE units.

### P2. Simple exponential smoothing (Practice Problem – Created for Revision)

- **Given:** A1=120; α=0.4; actuals: 120, 140, 160. Init F1=F2=120.
- **Steps:** F3=0.4×140+0.6×120=56+72=128. F4=0.4×160+0.6×128=64+76.8=140.8.
- **Answer:** Forecast period 4 ≈ 141.
- **Interpretation:** low α → smooth; raise α if series jumps.
- **Mistakes:** α outside [0,1]; wrong init; using Ft instead of At in first term.

### P3. Customer Economic Value (source values; recomputed as practice)

- **Given (source):** R=$50, F=6, M=40%, D=30%.
- **Steps:** Annual=50×6×0.40=$120. Lifetime=1/0.3≈3.33 yrs. V=120×3.33≈$400 (or 120/0.3).
- **Answer:** $400 per loyal customer. (₹ version: ₹12,000/yr → ₹39,960.)
- **Mistakes:** % as 40 instead of 0.40; lifetime as 0.3 instead of 1/0.3.

### P4. HR metric plug-ins (Practice Problem – Created for Revision)

- Revenue/emp: $10M ÷ 200 = $50,000. Offer rate: 34 ÷ 40 = 85% (threshold). Absenteeism: 60 ÷ 5,000 = 1.2%. DDHR ROI: (50,000−10,000)÷10,000 = 400%.

---

## 8. IMPORTANT DIAGRAMS & WORKFLOWS (with "how to draw")

1. **Delphi rounds** (§2-C mermaid). Draw: 6 boxes left→right with feedback loop; label anonymity + ≤3 rounds.
2. **Time-series decomposition** (§2-E). Draw 4 panels; label axes (time vs value); name each component + one example.
3. **Forecast-error computation.** `Actual+Forecast → et → |et|, et², |et|/At → average → MAD/MSE/RMSE/MAPE → select model`.
4. **SES intuition.** `Ft, At → α weight → F(t+1)`; note decreasing weights of older data.
5. **HW selection.** `Plot → stable? additive : multiplicative → smooth αβγ → forecast`.
6. **Predictive loop** (§2-P mermaid). 7 boxes with revise loop.
7. **CEV derivation chain.** `R×F×M → annual → ÷D (lifetime 1/D) → V`.
8. **ML learn→predict.** `Historical instances → algorithm+inductive bias → model → new instance → prediction`; annotate mortgage + supermarket cases.
9. **HR analytics pipeline.** `Business question → HRIS+external data → clean/bucket → stats/ML → visualise → C-suite decision → ROI`.
10. **HRP 4 steps** (§2-E mermaid). 5 boxes with gap diamond.
11. **SCNet orange/apple juice.** Suppliers→plant→bottling→DC→customer (material ↓); demand info (↑). Mark inbound/internal/external + upstream/downstream.
12. **Demand planning cycle.** `Data prep → initial forecast → market intel → reconcile → refine → monitor`.
13. **DDHR 8 steps.** Business plan → scope → primary → quantify → secondary → What → Why → case → ROI.

---

## 9. COMPARISON TABLES

### 9.1 Qualitative vs Quantitative forecasting

| | Qualitative/judgmental | Quantitative (time-series/causal) |
|---|---|---|
| Input | opinions, experience | historical data, variables |
| Data need | little/none | much history |
| Horizon | long-range, new products | short (series) / long (regression) |
| Example | Delphi on microprocessors | MA/SES/Holt-Winters; hospital regression |
| Weakness | subjective, slow | misses reversals, needs history |

### 9.2 Judgmental vs Statistical | 9.3 Time Series vs Causal

Judgmental catches reversals via indicators but is biased; statistical is reproducible but blind to intangibles → best practice: combine/adjust + validate value-add. Time-series extrapolates At (short-range); causal regresses on X's (long-range, explanatory).

### 9.4 Logic-driven vs Data-driven — see §2-N table (add: CEV vs hidden-combo ML).

### 9.5 Stationary vs Non-stationary | 9.6 Trend vs Seasonal vs Cyclical

Stationary: flat+noise → MA/SES. Non-stationary: trend/seasonal/cyclical → DES/HW/regression. Trend = slope; seasonal = fixed repeat (grocery weekends, gas year); cyclical = multi-year (fund rates).

### 9.7 Simple vs Double smoothing | 9.8 Additive vs Multiplicative HW

SES: 1 param α, level only, lags trend. DES: level+trend, for trending data. Additive: stable amplitude; multiplicative: changing amplitude; both αβγ; chart-first.

### 9.9 Training vs Development (source)

| | Training | Development |
|---|---|---|
| For | operatives | executives |
| Mode | reactive | pro-active |
| Aim | additional skills | total personality |
| Term | short | continuous |
| Objective | present need | future need |
| Initiative | management | individual |

### 9.10 HR vs People vs Workforce | 9.11 Voluntary vs Involuntary | 9.12 Time to Fill vs Hire

See §2-A/B. Voluntary = quits (experience gaps); involuntary = fired (hire quality). Fill = advertise→hire (process); hire = approach→accept (candidate experience).

### 9.13 Demand vs Inventory vs Supply planning

Demand: forecast need (balance surplus/shortage). Inventory: stock quantities/frequency (storage vs delivery). Supply: keep chain moving (source→make→distribute). Interact: demand forecast → inventory targets → supply execution → monitored fulfilment.

### 9.14 Strategic vs Tactical vs Operational supply-chain decisions — External Enrichment (not in source PDFs; standard framework)

| | Strategic (long-term, years) | Tactical (medium, months–quarters) | Operational (short, days–weeks) |
|---|---|---|---|
| Scope | network design, facility location, supplier selection, capacity | inventory planning, transportation/production planning, contracts | order processing, scheduling, dispatch, delivery |
| Example | VW dual-region sourcing; Schneider consolidation | safety-stock norms; ABC policies | daily replenishment; route slotting |

### 9.15 HR Analytics vs Supply Chain Analytics

| | HR | Supply chain |
|---|---|---|
| Object | people (hire→retire) | goods/info/funds (source→customer) |
| Data | HRIS + labour-market + history | sales + inventory + logistics + supplier |
| Models | turnover, hiring success, training ROI | demand forecast, ABC, fill-rate, risk |
| Cases | HP/Google attrition models | VW switching; RFID visibility |
| Goal | revenue/employee, retention | service at lowest cost (cost/service trade-off) |

### 9.16 Descriptive vs Predictive analytics (source §2-L/IV)

Descriptive: what happened (turnover rates last year). Predictive: what will happen (leave-in-12-months; quit-in-6-months) via stats/ML on cleaned history.

---

## 10. PRACTICAL / REAL-WORLD EXAMPLES (one-liners for exams)

- Microprocessors (Delphi); Leading Indicators (policy); grocery weekends + gas year + funds rates (series); restaurant CEV ₹39,960/$400; Macy's 4 lifestyles; spam/fraud/loan/ad (classification); Netflix/Amazon/coupons (association); J&J $13M (cause-effect); lettuce/calls/stroke (forecast/time-series); washer vs designer-clothes fraud (outliers); mortgage rules; supermarket GRP; HP 20%→<10%; Google 100k hires; BestBuy +$50M; Amazon Kindle; Facebook hiring; Nielsen $1/viewer; retailer vs construction HR data; 2008 gig shift; VW/Schneider/44%/RFID.

---

## 11. VIVA QUESTIONS & ANSWERS

**Q: What is business forecasting?** A: Choosing techniques by horizon + information to support decisions; three families: judgmental, time-series, causal.
**Q: Why Delphi anonymity?** A: Prevents dominance; unbiased exchange; convergence in ≤3 rounds.
**Q: Why does SES need only last forecast + actual?** A: Recursion folds all history into Ft with decaying weights (α strictly inside (0,1)).
**Q: High vs low α?** A: High follows recent jumps; low smooths noise.
**Q: MAD vs MSE?** A: MAD robust; MSE punishes big misses; RMSE adds units; MAPE adds scale-freedom.
**Q: When multiplicative?** A: Seasonal swings grow/shrink over time — see it on the plot first.
**Q: Logic vs data-driven?** A: Postulated (CEV) vs discovered-from-data (ML hidden combos); logic often first.
**Q: Correlation vs causation?** A: Predictive proxies suffice for forecasting; causal proof needs deeper design.
**Q: Why is ML ill-posed?** A: 6,561 possible supermarket models; data kills some; 27 remain and disagree unseen — bias must pick the generaliser.
**Q: Restriction vs preference bias?** A: Consideration set (linear-only; trees) vs preference order (GD path; shallow trees).
**Q: Collins definition?** A: Human-capital insight → revenue, cost, risk, strategy via integrated statistics.
**Q: Metric the C-suite wants?** A: Not raw quits — strategic-role quits + cost + profit impact.
**Q: HRP in one breath?** A: Supply audit → demand forces → forecast vs strategy → sourcing + compliance.
**Q: Training vs development?** A: Operatives/present/management vs executives/future/individual.
**Q: Material vs information flow?** A: Goods downstream; demand upstream; sharing cuts overproduction.
**Q: ABC logic?** A: Few A-items dominate revenue — control them tightest.
**Q: Descriptive vs predictive HR?** A: Turnover last year vs who leaves next 12 months.
**Q: HP vs Google lesson?** A: Predict timing of quits, not just causes; predict success before hiring.

---

## 12. COMMON EXAM MISTAKES

1. n = data points (it's #forecasts). 2. MAPE without ÷At or ×100; ÷0. 3. α outside [0,1]; wrong SES init. 4. MA on trending/seasonal data without noting lag. 5. Additive vs multiplicative swapped (check amplitude!). 6. Delphi without anonymity/rounds. 7. CEV % as 40 not 0.40; lifetime as D not 1/D. 8. Calling memorisation "learning" (supermarket counter). 9. Fill vs hire swapped; voluntary vs involuntary swapped. 10. Bullwhip/decision-typology presented as "from PDF" — they aren't; label External Enrichment. 11. Inventing page numbers or "will appear" predictions. 12. Giant paragraphs instead of headings+table+diagram.

---

## 13. LAST-MINUTE REVISION SHEET

- **Definitions:** Delphi; stationary; MAD/MSE/RMSE/MAPE; SES+α; additive/multiplicative; CEV; classification/association; predictive loop; supervised ML; generalisation; inductive bias; Collins HR analytics; HR/People/Workforce; HRP; material/information flow; ABC.
- **Formulas:** MA; et; MAD; MSE; RMSE; MAPE; SES (+init); DES F=at+m·bt; V=(R×F×M)/D + 1/D; 10 HR metrics; ROI; ABC splits.
- **Diagrams:** Delphi; 4-panel series; error flow; predictive loop; CEV chain; HRP; SCNet juice; demand cycle.
- **Comparisons:** logic vs data; additive vs multiplicative; SES vs DES; training vs development; fill vs hire; descriptive vs predictive; HR vs SC analytics.
- **Workflows:** Delphi rounds; 8-step modelling; HRP 4; DDHR 8; demand best-practice; OD 3.
- **Top 15-mark:** accuracy measures; SES/DES; Holt-Winters; series components; HR analytics system; HRP; SCNet; applications+cases.
- **Top 2-mark:** §4 Q1–65.
- **Confused pairs:** MAD vs MSE; RMSE units; fill vs hire; voluntary vs involuntary; chain vs network; restriction vs preference; additive vs multiplicative.

**Final 30-min checklist:** ☐ formulas recited ☐ CEV numbers ☐ ABC splits ☐ Collins 4 outcomes ☐ HRP 4 steps ☐ Delphi rounds ☐ Top-5 models ☐ 8 modelling steps ☐ 9 apps + 4 cases with numbers ☐ 3 diagrams sketched.

---

## 14. ONE-DAY REVISION PLAN

| Session | Time | Focus | Output |
|---|---|---|---|
| 1 | 90 min | Unit III fundamentals (categories, Delphi, indicators, series) | 4-panel sketch + Delphi flow |
| 2 | 120 min | Numericals (MA, MAD/MSE/RMSE/MAPE, SES, CEV) | Solve §7 P1–P3 unaided |
| 3 | 60 min | HW + regression + practice-of-forecasting | additive/multiplicative rule |
| 4 | 90 min | Logic/data + mining + predictive (Top-5, algos, 8 steps) | workflow sketch |
| 5 | 60 min | ML (mortgage, supermarket, bias) | explain ill-posed aloud |
| 6 | 90 min | HR analytics + metrics + HRP + training | 10-metric table from memory |
| 7 | 90 min | SCNet + demand/inventory/logistics + applications/cases | juice diagram + case numbers |
| Final | 60 min | §3 blueprints + §4 rapid-fire + §6 + §13 checklist | 1-page cheat sheet |

---

## 15. FINAL HIGH-PRIORITY CHECKLIST

| Topic | Unit | Conceptual | Numerical | Diagram | 15-Mark | Priority |
|---|---|---|---|---|---|---|
| Forecast accuracy MAD/MSE/RMSE/MAPE | III | ✅ | ✅ | ✅ | ✅ | 🔴 Very High |
| SES / DES | III | ✅ | ✅ | ✅ | ✅ | 🔴 Very High |
| Holt-Winters add/mult | III | ✅ | ➖ | ✅ | ✅ | 🔴 Very High |
| Series components | III | ✅ | ➖ | ✅ | ✅ | 🔴 Very High |
| Delphi + indicators | III | ✅ | ➖ | ✅ | ✅ | 🟠 High |
| Logic vs data + CEV | III | ✅ | ✅ | ➖ | ✅ | 🟠 High |
| Data mining 4 + cases | III | ✅ | ➖ | ➖ | ✅ | 🟠 High |
| Predictive workflow/Top-5/algos/steps | III | ✅ | ➖ | ✅ | ✅ | 🟠 High |
| ML: supervised/ill-posed/bias | III | ✅ | ➖ | ✅ | ✅ | 🟠 High |
| HR analytics system + metrics | IV | ✅ | ✅ | ✅ | ✅ | 🔴 Very High |
| HRP 4 steps | IV | ✅ | ➖ | ✅ | ✅ | 🔴 Very High |
| SCNet + flows + juice examples | IV | ✅ | ➖ | ✅ | ✅ | 🔴 Very High |
| Demand/inventory/logistics | IV | ✅ | ➖ | ✅ | ✅ | 🟠 High |
| Applications + HP/Google/BestBuy | IV | ✅ | ➖ | ➖ | ✅ | 🔴 Very High |
| Training/OD/best practices | IV | ✅ | ➖ | ➖ | ✅ | 🟠 High |
| Bullwhip / decision tiers / hourly model | — | ✅ | ➖ | ✅ | ➖ | 🟡 Moderate (External Enrichment only) |

---

## APPENDIX: SOURCE TRACEABILITY & HONESTY NOTES

- Unit III concepts/terms/examples/numbers: `UNIT III  NOTES .pdf`, pp. 1–24 (p. references in §2 inline: Delphi p.1; indicators p.2; series pp.2–4; MA/errors pp.5–6; SES/DES pp.7–8; HW/regression pp.8–9; logic/data pp.10–11; mining pp.12–13; predictive pp.13–16; ML pp.16–24).
- Unit IV concepts/terms/examples/numbers: `UNIT IV NOTES.pdf`, 49 pp. (HR analytics pp.1–10; HRP pp.10–13; training/OD pp.13–17; SCNet pp.17–22; DDHR pp.23–28; demand pp.28–31; inventory pp.31–35; logistics pp.36–41; applications pp.42–49).
- No page numbers invented beyond these ranges; equation *notation* is standard-form External Enrichment (concepts remain source-derived).
- "Source variation – verify with faculty/class notes": CEV appears in both ₹ (p.10) and $ (p.11) versions — same model, different currency illustration. Bullwhip, decision tiers, hourly-employee model, titled training-design steps: not in provided PDFs.
- Quality gate: both PDFs examined; chat topic list incorporated; units consolidated (no per-PDF files); diagrams identified; formulas + numericals + 15/2-mark + viva + tables + applications + mistakes + revision + plan + priority matrix included in this single file.

> [!IMPORTANT]
> Labels 🔴/🟠/🟡 are study priorities, never exam predictions. Anything marked External Enrichment was added only where the source was silent — keep it separate in exam answers unless your faculty taught it.
