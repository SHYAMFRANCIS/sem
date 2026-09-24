# CCW331 – BUSINESS ANALYTICS
## Semester Examination Master Study Material

> Complete exam-oriented preparation material based on UNIT I NOTES.pdf, UNIT II NOTES.pdf and the study context provided.
> Single-file system: understand → memorize → diagram → 15-mark / 5-mark / 2-mark / viva / case-study → revise.

---

## Table of Contents

- [PART I – COURSE OVERVIEW](#part-i--course-overview)
- [PART II – UNIT I: INTRODUCTION TO BUSINESS ANALYTICS](#part-ii--unit-i-introduction-to-business-analytics)
  - [U1-Q1 Analytics, Data Science & Data-Driven Process](#u1-q1--analytics-data-science--data-driven-decision-process)
  - [U1-Q2 Data Manipulation, Visualization & Statistical Analysis](#u1-q2--data-manipulation-data-visualization--statistical-analysis)
  - [U1-Q3 Business Analytics Process & Lifecycle](#u1-q3--business-analytics-process-5-steps--lifecycle-6-steps)
  - [U1-Q4 Four Types of Analytics](#u1-q4--four-types-of-analytics-descriptive-diagnostic-predictive-prescriptive)
  - [U1-Q5 Problem Definition, Collection, Preparation](#u1-q5--business-problem-definition-data-collection--data-preparation)
  - [U1-Q6 Hypothesis, Modeling, Validation, Evaluation](#u1-q6--hypothesis-testing-modeling-model-validation--model-evaluation)
  - [U1-Q7 Interpretation, Deployment & Iteration](#u1-q7--interpretation-deployment--iteration)
- [PART III – UNIT II: BUSINESS INTELLIGENCE](#part-iii--unit-ii-business-intelligence)
  - [U2-Q8 Data Warehouse](#u2-q8--data-warehouse-in-detail)
  - [U2-Q9 Data Mart & Types](#u2-q9--data-mart-and-its-types)
  - [U2-Q10 DW vs Data Mart](#u2-q10--data-warehouse-vs-data-mart-detailed-comparison)
  - [U2-Q11 Knowledge Management](#u2-q11--knowledge-management-in-detail)
  - [U2-Q12 Types of Decisions](#u2-q12--types-of-managerial-decisions)
  - [U2-Q13 Simon Decision-Making Process](#u2-q13--decision-making-process-simons-model)
  - [U2-Q14 MIS / DSS / ESS / GDSS](#u2-q14--decision-support-systems-misdssessgdss)
  - [U2-Q15 Business Intelligence](#u2-q15--business-intelligence-in-detail)
  - [U2-Q16 OLAP + Analytic Functions + Association Rules](#u2-q16--olap-analytic-functions--association-rule-mining)
- [PART IV – MASTER EXAM PREPARATION](#part-iv--master-exam-preparation)
  - [Master Definitions](#master-definitions-important-definitions)
  - [Master Comparison Tables](#master-comparison-tables)
  - [Important Workflows](#important-workflows-exam-drawable)
  - [Important Diagrams to Practice](#important-diagrams-to-practice)
  - [Potential 15-Mark Questions](#potential-15-mark-questions)
  - [Potential 5-Mark Questions](#potential-5-mark-questions)
  - [Important 2-Mark Questions](#important-2-mark--short-answer-questions)
  - [Viva Questions](#viva-and-conceptual-questions)
  - [Case Studies](#case-study--application-based-questions)
- [PART V – LAST-MINUTE REVISION](#part-v--last-minute-revision--exam-strategy)
  - [Exam Strategy](#semester-exam-strategy)
  - [Last-Minute Sheet](#last-minute-revision-sheet-ultra-concise)
  - [Memory Aids](#memory-aids-mnemonics)
  - [Source Traceability & Quality Checklist](#source-traceability--quality-control)

---

# PART I – COURSE OVERVIEW

## Course Scope

**CCW331 Business Analytics = Unit I (Analytics foundations) + Unit II (BI / DW / Decisions).**

- Unit I keywords: Analytics, Data Science, Manipulation, Visualization (8 charts), Statistical Analysis, BA Process (5 steps), Lifecycle (6 steps), 4 Analytics Types, Problem Definition, Collection (7 methods + 3 party types), Preparation (Acquire/Explore/Cleanse/Transform), Hypothesis (H0/H1, Type I/II, t-test), Modeling (TC=F+VQ, deterministic/stochastic, uncertainty/risk), Validation (4 elements + Excel NS/NY), Evaluation (Hold-Out vs k-fold), Interpretation (Qual vs Quant), Deployment/Iteration (Agile pros/cons).
- Unit II keywords: Data Warehouse (Enterprise/ODS/Mart, Load/Warehouse/Query managers, MarkLogic/Oracle/RedShift), Data Mart (Dependent/Independent/Hybrid, Tableau/PowerBI/QlikView, ETL), KM (Explicit/Tacit, N-A-G-S-D-U-F, Drucker, Intranets/Lotus/MS-Exchange), Decisions (Structured/Semi/Unstructured × Lower/Middle/Senior), Simon (I-D-C-I iterative), MIS/DSS/ESS/GDSS + Scorecard FBCL + 1960s/70s/80s + 6 trends, BI (Extract-Clean-Query, 4 users, 5 tools, 1.5 yr), OLAP (Source-Access-Engine-Frontend, ROLAP/MOLAP/HOLAP/Specialized, Drill/Roll/Slice/Dice/Pivot), Association (S=0.4/C=0.67/L=1.11), Analytic Functions (OVER/PARTITION/ORDER/ROW-RANGE, RANK/SUM).

## Important Exam Areas (Very High Priority)

1. BA Lifecycle 6 steps + diagram. 2. Four analytics types + comparison. 3. DW architecture + pros/cons/tools. 4. Data Mart 3 types + DW vs Mart. 5. KM 7 steps + Explicit vs Tacit. 6. Decision types × levels. 7. Simon I-D-C-I + MIS/DSS/GDSS support + iterative reason. 8. MIS/DSS/ESS/GDSS + Scorecard. 9. BI 3 steps + users/tools. 10. OLAP layers + types + 5 ops. 11. Association S/C/L + Analytic OVER clause.

## 15-Mark Preparation Strategy

Use for every answer: **Introduction (1) → Definition (2) → Need (1) → Diagram (2-3) → Detailed steps + Example (6-7) → Advantages/Disadvantages/Applications (2) → Conclusion (1)**. Underline keywords, draw box diagram, add one table + one business example (sales/marketing/banking/healthcare/retail/e-commerce).

---

# PART II – UNIT I: INTRODUCTION TO BUSINESS ANALYTICS

> Source: UNIT I NOTES.pdf unless marked otherwise.

## U1-Q1 – Analytics, Data Science & Data-Driven Decision Process

## 1. Introduction
Every organization tracks KPI (Key Performance Indicators) – market share, profitability, sales growth, ROI, customer satisfaction – and factors impacting KPIs. Analytics provides the body of knowledge to quantify, monitor and improve them.

## 2. Definition
> **Analytics** is a body of knowledge consisting of statistical, mathematical and operations research techniques, and AI techniques such as machine learning and deep learning algorithms, data collection and storage, data management processes such as ETL (Extraction, Transformation, Loading).
> **Data Science** is an interdisciplinary field – amalgamation of data manipulation, data visualization, statistical analysis, and Machine Learning. A Data Scientist is a magician who performs tricks with data.
> **Additional explanation:** General academic context – Data Science extends Analytics with product/model building.

## 3. Core Concept
Analytics = Techniques + Data + Management → Decision. Data Science = 4 sub-domains with equal importance.

## 4. Need / Objectives
- Data-driven (not gut-feel) decisions; competitive strategy; handle missing/incorrect data; select best model via validation.

## 5. Architecture / Workflow / Process

```text
1. Identify Problem / Opportunity
  ↓
2. Identify Data Sources (Primary & Secondary)
  ↓
3. Pre-process (missing / incorrect)
  ↓
4. Split Train / Validation
  ↓
5. Build Models → Best on Validation
  ↓
6. Implement Solution / Decision / Product
```

## 6. Detailed Explanation
1. **Identify problem:** value-creation opportunity. 2. **Sources:** primary (own) + secondary (existing). 3. **Pre-process:** clean missing/incorrect. 4. **Split:** training to learn, validation to select. 5. **Build:** compare models on validation performance. 6. **Implement:** deploy decision/product.
- **Data Science 4 parts:** manipulation (organize/readable via DML), visualization (graphic correlations), statistical analysis (samples → patterns), ML (learn/predict).

## 7. Example
Retail chain: problem = falling repeat purchase → sources = POS (primary) + census (secondary) → clean duplicates → 80/20 split → regression vs tree, best on validation → implement targeted coupon.

## 8. Advantages
- Objective, repeatable; unified view; validation reduces risk; competitive edge.

## 9. Limitations / Disadvantages
- Depends on data quality; needs ETL/storage; needs skilled scientists.

## 10. Applications
- Sales forecasting, churn, credit scoring, operations.

## 11. Comparison Table – Business Analytics vs Data Science

| Aspect | Business Analytics | Data Science |
|---|---|---|
| Definition | Body of knowledge for decisions | Interdisciplinary amalgamation (4 fields) |
| Includes | Stats, Maths, OR, AI/ML/DL, ETL, management | Manipulation, Visualization, Stats, ML |
| Output | Decision / product | Insights + models + products |
| User | Managers / analysts | Data Scientists / engineers |

## 12. Important Exam Points
1. Analytics definition must list stats + maths + OR + AI/ML/DL + ETL + collection/storage/management. 2. 6 data-driven steps in order. 3. Primary vs Secondary. 4. Train/Validation purpose. 5. ETL expansion. 6. DS = 4-part amalgamation. 7. Magician phrase = 2-mark bait.

## 13. Quick Revision
Analytics = Stats+Maths+OR+AI/ML+ETL. 6 steps Problem→Sources→Preprocess→Split→Build→Implement. DS = Manip+Viz+Stats+ML.

## 14. Conclusion
Analytics gives knowledge base, 6-step process gives path, Data Science gives interdisciplinary execution for KPI improvement.

---

## U1-Q2 – Data Manipulation, Data Visualization & Statistical Analysis

## 1. Introduction
Before modeling, raw disparate data must be made readable (manipulation), visible (visualization via BI pipeline), and meaningful (statistics).

## 2. Definition
> **Data Manipulation (= Data Preparation):** process of organizing information to make it readable/understandable via DML (adding/deleting/altering), to clean/organize/transform disparate data for decisions; turns static data into fuel for BI.
> **Data Visualization:** practice of converting raw info (text/numbers/symbols) into graphic format to show logical correlations, inclinations, tendencies, patterns.
> **Statistical Analysis:** process of collecting and analyzing samples to uncover patterns/trends and predict next for scientific decisions.

## 3. Core Concept
Manipulate → Visualize → Statistically confirm.

## 4. Need / Objectives
- Consistency (unified view), Usability (cleanse/organize), Forecasting (historical→future), Cleansing (keep what matters: trends, buyer behaviour, financial insights).

## 5. Architecture / Workflow / Process

```text
BI Data Processing:
1. Define Sources / Types / Transform / DB quality
  ↓
2. Source from Google Analytics / ERP / CRM / SCM
  ↓
3. API → Staging → Clean / Map / Standardize (unified format, rewrite base language)
  ↓
4. Move to Database / Data Warehouse → Visual Tool reads → Chart
```

## 6. Detailed Explanation
**Manipulation importance:** Consistency, Usability, Forecasting, Cleansing.
**8 Visuals – When to use:**
1. **Bar chart** – compare units; clusters/stacked for segments; horizontal for long labels. Ex: monthly sales.
2. **Pie chart** – composition / parts-to-whole. Ex: ice-cream flavour %.
3. **Line graph** – value over time; combinable with bars. Ex: sales by payment method.
4. **Box plot** – distribution: min/max/median/Q1/Q3, deviation, outliers as out-of-area dots.
5. **Scatter plot** – distribution/quality on X-Y dots; limitation = only 2 axes. Ex: income vs age.
6. **Radar/Spider** – radial line chart, multi-axis multi-angle comparison.
7. **Dot/Density map** – dots on map for geographical domain.
8. **Funnel chart** – narrowing correlations / process stages with % + colour (traffic→subscribers→contacted support drop).
- Selection: dataset specifics + audience + connection logic (comparison/distribution/relationship/process) + output purpose.
**Statistics uses:** summarize in graph; mean; clustered vs spread (similarities); future prediction; hypothesis testing. Business: poor sales staff, customer trends, top product lines, audits, regional variation.

## 7. Example
Bank: manipulate (unify core + CRM), visualize (line = balance trend, pie = product mix, funnel = lead→account), statistics (mean balance, spread by region, predict attrition).

## 8. Advantages
- Unified consistent view; fast pattern spotting; summarises big data; supports non-analysts via reports.

## 9. Limitations / Disadvantages
- Wrong chart misleads; over-cleaning loses signal; sample bias.

## 10. Applications
- Marketing/sales dashboards, demographic maps, financial forecasting.

## 11. Comparison Table

| Technique | Focus | Output |
|---|---|---|
| Manipulation | Readable/consistent via DML | Clean dataset |
| Visualization | Graphic correlations | 8 charts |
| Statistics | Sample patterns | Summary/prediction/test |

## 12. Important Exam Points
1. Manipulation = preparation, DML, 4 advantages (Consistency/Usability/Forecasting/Cleansing). 2. Viz purpose line verbatim. 3. BI pipeline 4 stages + GA/ERP/CRM/SCM + clean/map/standardize. 4. All 8 when-to-use lines. 5. Stats 5 purposes + 5 business uses.

## 13. Quick Revision
DML→Clean→BI (Define→Source GA/ERP/CRM/SCM→Stage clean/map/stand→Warehouse)→8 charts (Bar compare, Pie whole, Line time, Box distrib, Scatter XY, Radar multi, Dot map, Funnel stages)→Stats (summarize/mean/spread/predict/test).

## 14. Conclusion
Manipulation fuels, BI pipeline delivers, 8 visuals reveal, statistics validates – together they make raw data decision-ready.

---

## U1-Q3 – Business Analytics Process (5 Steps) & Lifecycle (6 Steps)

## 1. Introduction
Process = how to do one project systematically with least discrepancies; Lifecycle = ever-improving loop with ROI.

## 2. Definition
> **BA Process (5):** Business Problem Framing → Analytics Problem Framing → Data → Methodology Selection & Model Building → Deployment.
> **BA Lifecycle (6):** Identifying Problem → Exploring Data → Analysis → Prediction & Optimization → Decision & Evaluating Outcome → Optimizing & Updating.

## 3. Core Concept
Frame business gap as data problem → clean data dictates methodology → test real-time (expected vs real) → iterate → ever-improving DB.

## 4. Need / Objectives
- Systematic organized step actions; link stakeholder inefficiency to metrics/models; compare multiple models on crucial metrics.

## 5. Architecture / Workflow / Process

```text
PROCESS (5):
Business Problem Framing
  ↓
Analytics Problem Framing (metrics/points)
  ↓
Data (obtain + clean false/corrupt → usable)
  ↓
Methodology Selection & Model Building (custom models, multi-model compare)
  ↓
Deployment (real-time test → insights → optimum strategy → expected vs real → reiterate or implement)

LIFECYCLE (6 - loop):
1 Identifying Problem → 2 Exploring Data → 3 Analysis
 → 4 Prediction & Optimization → 5 Decision & Evaluate → 6 Optimizing & Updating → (loop)
```

## 6. Detailed Explanation
**Process:** (1) Business framing e.g. why supply chain ineffective / losing sales with stakeholders. (2) Analytics framing: metrics/points to analyze. (3) Data: obtain + clean corrupt/false. (4) Methodology: data dictates method; build/compare multiples. (5) Deployment: real-time test, expected vs real, reiterate/modify or implement.
**Lifecycle:** 1) Identify: crisis/need/optimize; break into goals; what data? sufficient? 2) Explore: gather + cleanse junk/empty; missing computations, remove outliers (heavy accuracy impact), new combo variables, time-series plots. 3) Analysis: hypothesis testing/correlation etc.; pivot target variable + factors/assumptions; slice/compare → actionable insights. 4) Prediction/Optimization: proactive; neural nets/decision trees; hidden relationships; multi-model most-accurate wins; what-if parameters. 5) Decision/Evaluate: viable plan → implement → wait → measure outcomes. 6) Optimize/Update: optimize plan if possible; register outcomes; ever-improving DB → closer to max optimization; evaluate ROI.

## 7. Example
Supply chain: Frame late delivery → Frame as lead-time prediction → obtain ERP+GPS clean → compare regression vs tree → deploy pilot route, expected 2-day vs real 2.3-day → reiterate; lifecycle updates DB monthly, ROI tracked.

## 8. Advantages
- Least discrepancies; real-time validation; continuous ROI improvement.

## 9. Limitations / Disadvantages
- Framing error propagates; needs sufficient clean data; iteration time-cost.

## 10. Applications
- All sectors; approach differs by business model but steps generalizable.

## 11. Comparison Table – Process vs Lifecycle

| Feature | 5-Step Process | 6-Step Lifecycle |
|---|---|---|
| Focus | Single execution | Continuous loop + ROI + ever-improving DB |
| Keywords | Expected vs real, reiterate | Outliers, new variables, time-series, pivot target, slice/compare, what-if, neural/tree |
| End | Implement | Optimize & Update |

## 12. Important Exam Points
1. Both sequences verbatim in order. 2. Deployment trio: real-time, expected vs real, reiterate. 3. Explore trio: missing/outliers/new variables + time-series. 4. Analysis trio: pivot target, slice/compare, hypothesis/correlation. 5. Prediction pair: neural/tree + what-if. 6. Step 6 pair: ever-improving DB + ROI. 7. Always draw both diagrams.

## 13. Quick Revision
5: B-Frame→A-Frame→Data→Method→Deploy(expected vs real). 6: Identify→Explore(clean/outlier)→Analyse(pivot/slice)→Predict(tree/what-if)→Decide→Optimize(ROI/DB).

## 14. Conclusion
Process delivers optimum strategy; Lifecycle keeps it alive, measured and ROI-positive.

---

## U1-Q4 – Four Types of Analytics (Descriptive, Diagnostic, Predictive, Prescriptive)

## 1. Introduction
For various workflow stages huge data is processed; four types together answer what is going on → why → what will → what to do. Implemented in stages; none inherently better; can jump to prescriptive if key area known.

## 2. Definition
> **Descriptive:** describing/summarising existing data via BI to understand what has happened.
> **Diagnostic:** focus past performance to determine what + why; often analytic dashboard.
> **Predictive:** predict possible outcome (probabilities, not certainty) via stats/ML.
> **Prescriptive:** predictive + recommend course(s) of action; strong feedback loop learning action→outcome.

## 3. Core Concept
Maturity ↑ value ↑ complexity ↑. Descriptive = 80% of BA.

## 4. Need / Objectives
- Summarise for investors/shareholders/managers; address strengths/weaknesses; strategize; optimize functions.

## 5. Architecture / Workflow / Process

```text
Descriptive (What?) — aggregation + mining
  ↓
Diagnostic (Why?) — drill-down / discovery / correlations / probabilities
  ↓
Predictive (What will? p) — random forests / SVM / Python/R/RapidMiner
  ↓
Prescriptive (What to do?) — optimization / simulation / recommendation + feedback loop
```

## 6. Detailed Explanation
1. **Descriptive (simplest):** crunch big data to chunks; advanced analytics/BI = descriptive stats (mean/median/max/%); 80% of BA; aggregation + mining (not estimation); mine history → consumer behaviour → targeted marketing/service; tools MS Excel/MATLAB/SPSS/STATA.
2. **Diagnostic:** drill-down/discovery/mining/correlations; probabilities/likelihoods/distributions; e.g. time-series sales why up/down year X; limited actionable (only causal/sequences backward); techniques attribute importance/PCA/sensitivity/conjoint + classification/regression training.
3. **Predictive:** builds on descriptive; forecasts probabilities; e.g. sentiment (social opinions → positive/negative/neutral); needs trained scientists; tools Python/R/RapidMiner; relies on existing data; tuned → sales/marketing forecasts; beyond standard BI.
4. **Prescriptive:** basis predictive + suggest favourable outcomes/courses; feedback constantly learns; optimize desired function e.g. cab GPS minimize distance/time; recommendation engines; simulation combining KPIs; optimization works on prior forecasts; final frontier; budding stage, few firms fully use, predictive advances pave way.

## 7. Example
E-com: Descriptive 10k orders; Diagnostic delivery delay correlation; Predictive 70% repeat if coupon (random forest); Prescriptive optimize coupon+route via simulation + feedback.

## 8. Advantages
- Descriptive easy/ubiquitous; Diagnostic root-cause; Predictive proactive; Prescriptive actionable optimal.

## 9. Limitations / Disadvantages
- Descriptive only past; Diagnostic limited actionable; Predictive only probabilities + needs experts; Prescriptive complex/budding.

## 10. Applications
- Dashboards, churn why-analysis, sentiment forecast, GPS/recommender optimization.

## 11. Comparison Table

| Type | Q | Techniques / Tools | Exam hook |
|---|---|---|---|
| Descriptive | What happened? | Aggregation+mining, mean/median/max/%; Excel/MATLAB/SPSS/STATA | 80%, BI, strengths/weaknesses |
| Diagnostic | Why? | Drill-down/discovery/mining/correlations; PCA/sensitivity/conjoint/classif | Probabilities, limited actionable |
| Predictive | What will? | Random forests/SVM; Python/R/RapidMiner; sentiment | Probabilities not certainty |
| Prescriptive | What to do? | Optimization/simulation/recommenders + feedback | Cab GPS, final frontier, budding |

## 12. Important Exam Points
1. Four Qs What/Why/What will/What to do. 2. 80% line. 3. Tool lists verbatim. 4. Diagnostic limited actionable. 5. Predictive = probabilities + sentiment example. 6. Prescriptive = feedback + GPS + recommenders + simulation + final frontier + budding. 7. Sequential not mandatory.

## 13. Quick Revision
Desc(What-80%-Excel)→Diag(Why-limited-PCA)→Pred(Prob-RF-Python-sentiment)→Presc(Action-GPS-feedback-frontier-budding).

## 14. Conclusion
From summarising past to prescribing optimal future, value rises with complexity; prescriptive is the final frontier.

---

## U1-Q5 – Business Problem Definition, Data Collection & Data Preparation

## 1. Introduction
True business problem = gap desired vs actual without obvious resolution; needs consistent system + methodological legal/ethical collection (lifecycle step 2) + validating preparation (analysis only as good as preparation).

## 2. Definition
> **Problem:** situation creating gap desired–actual.
> **Data Collection:** methodological gathering about specific subject; must be complete + legal/ethical else inaccurate + far-reaching consequences.
> **Data Preparation (=pre-processing):** cleaning/consolidating raw prior to analysis; validity/power of analysis only as good as preparation.

## 3. Core Concept
Define→Prioritize→Root-cause→Solve→Implement; Collect (1st/2nd/3rd-party, qual/quant) via 7 methods; Prepare (Acquire/Explore/Cleanse/Transform, non-linear iterative) with Accessibility/Transparency/Repeatability.

## 4. Need / Objectives
- Standard system, root causes, short interruptions + long plans, see challenges as opportunities; right question/subjects/timeframe/method/budget; trust/understand/ask better → accurate → better outcomes.

## 5. Architecture / Workflow / Process

```text
Problem: Identify/Define → Prioritize(size/impact/urgency) → Root-cause → Solutions → Evaluate(ROI/feasibility) → Plan/Implement
Collection factors: Question → Subjects → Timeframe → Method
Preparation: Acquire → Explore → Cleanse → Transform (↺ revisit)
```

## 6. Detailed Explanation
**Problem importance + 4 effective steps:** 1) Details (procedures/actions/rules, specific outcome, no assumed solution) 2) Brainstorm (alone/team, stakeholders, write all) 3) Evaluate (feasibility/resources/ROI, firm root-cause decision) 4) Action (detailed plan, approvals, execute).
**Collection:** 1st-party (own users, most valuable trusted behaviour/thoughts), 2nd (partner's 1st), 3rd (aggregated rented/sold, no connection). Qual (contextual) vs Quant (numeric). 7 methods: 1) Surveys (physical/digital, scale, cheap/free or firm cost; watch collection bias wording + subject bias social acceptability → pair with behavioural). 2) Transactional tracking (each purchase → targeted marketing, seamless via e-com/POS). 3) Interviews (1-1) / Focus groups (several, live product reactions; craft neutral; time/costly, facilitator). 4) Observation (candour, witness confusion real-time; hard setup, third-party record/beta; qual+quant). 5) Online tracking (pixels+cookies behavioural/content interest/dwell; free/easy vs fee; self-maintaining; privacy legal/ethical compliance). 6) Forms (qual demo/contact, cheap, gate webinars/newsletters → remarketing). 7) Social monitoring (follower interests e.g. sustainability spike; built-in + third-party multi-channel).
**Preparation strategy:** Accessibility (single truth any skill), Transparency (audit/refine every step), Repeatability (streamline). Steps: Acquire (IT Excel/CSV or self-serve SQL/Oracle/SPSS/AWS/Snowflake/Salesforce/Marketo), Explore (visual + range/mean/std; segment if large; discuss anomalies with owners; disqualify poor quality – amplified downstream), Cleanse (entry errors, duplicates/outliers, missing, masking PII), Transform (pivot orientation, date formats, aggregate sales/time – varies by software).

## 7. Example
Event feedback: problem = low retention gap → collect survey + transactional + social → prepare acquire CSV, explore mean satisfaction, cleanse dedup/mask emails, transform pivot sessions × days + aggregate.

## 8. Advantages
- Systematic; 360° view; valid repeatable analysis.

## 9. Limitations / Disadvantages
- Biases; cost/time; privacy; time-intensive iterative prep.

## 10. Applications
- Events, e-com personalization, product features, web UX, webinars.

## 11. Comparison Table – 7 Methods

| Method | Strength | Watch-out |
|---|---|---|
| Surveys | Scale, cheap | Collection + subject bias |
| Transactional | Accurate purchase | Past only |
| Interviews/Groups | Depth, live reaction | Time/cost |
| Observation | Candour | Setup difficulty |
| Online (pixel/cookie) | Behavioural auto | Privacy/compliance |
| Forms | Demographic/contact | Response rate |
| Social | Real-time interest | Noise |

## 12. Important Exam Points
1. Gap definition. 2. 6 problem steps + 4 effective steps. 3. 1st/2nd/3rd + qual/quant + 4 factors. 4. All 7 methods + biases/pixels/cookies/privacy keywords. 5. Prep mantra validity + A/T/R. 6. A-E-C-T + cleanse 4 + transform 3 examples.

## 13. Quick Revision
Gap→(Identify-Prioritize-Root-Solutions-Evaluate-Implement)→Collect Q-S-T-M via S-T-I-O-O-F-S→Prep A-E-C-T (mask/pivot/dates/agg) with A/T/R.

## 14. Conclusion
Precise gap + methodological legal collection + rigorous repeatable preparation = trustworthy analysis.

---

## U1-Q6 – Hypothesis Testing, Modeling, Model Validation & Model Evaluation

## 1. Introduction
Hypothesis proves assumption (sodium bias?), Model abstracts reality (TC=F+VQ), Validation (independent regulatory) + Evaluation (Hold-Out/k-fold) prove model will work in future without overfitting.

## 2. Definition
> **Hypothesis testing:** testing supposition re statistical parameter with plausible evidence. H1 (research, relationship not chance), H0 (nullify, no relation only chance), Non-directional (relation no direction), Directional (A→B direction), Statistical (verifiable via sampling).
> **Model:** abstraction of real system (verbal/graph/flowchart/math/spreadsheet) capturing important features.
> **Validation:** set of processes verifying models perform as expected, limitations/assumptions/impact; by independents not owners.
> **Evaluation:** finding best representing data + future performance; train-data evaluation unacceptable (overoptimistic/overfitted).

## 3. Core Concept
State H0/H1 → α → test → rule → compute → decide → interpret (Type I/II, one/two-tailed); Decide via Data/Uncontrollable/Decision vars → optimize objective → deterministic vs stochastic; Validate 4 elements; Evaluate Hold-Out vs k-fold + Classification vs Regression.

## 4. Need / Objectives
- Verify plausibility (odd-average-even example); handle uncertainty vs risk; meet business/regulatory needs; avoid overfitting.

## 5. Architecture / Workflow / Process

```text
Hypothesis 7 steps: H0/H1 → α (0.05/0.1/0.01, Type I prob) → Test (t) → Rule (Reject if t>crit, 1-tail α / 2-tail α/2) → Compute → Decide → Interpret (chance only, check outliers/replicates/competence)
Model: Data(const) + Uncontrollable(change, uncertain) + Decision(controllable) → TC=F+VQ → Assumptions → Optimize objective → Optimal solution
Validate: Conceptual + System + Data/Quality + Process
Evaluate: Hold-Out (Train/Valid/Test) vs k-fold (k models, leave-one-out) → Classif vs Regress
```

## 6. Detailed Explanation
**Types + Errors:** Type I = reject true H0; Type II = not reject false H0. Teacher ex: H0 pass, H1 fail; fail good student = I, pass weak = II. One-tailed (one direction) vs Two-tailed (both).
**Sodium ex (must memorize):** certified 250 mg/kg, n=7, mean 274, s=21. H0 x̄=250, H1 x̄≠250. α=0.05. t=|x̄-μ|√n/s =3.024, df=6, crit 2.447 (=T.INV.2T(0.05,6)). 3.024>2.447 → reject H0 → significantly different (bias high). Interpret cautiously: statistically significant = more than chance; check outliers/replicates/procedure/competence + repeat.
**Limitations:** cannot prove truth; sample-specific; Type I/II possible; assumptions/requirements must hold.
**Decision models:** inputs Data (costs/capacities/distances), Uncontrollable (demand/inflation/returns), Decision (quantities/staffing/allocations); spreadsheets ideal (data/scenarios/presentation). TC=F+VQ (V unit var, F fixed, Q qty). Assumptions simplify/tractable or characterize history (price elasticity = %Δdemand/%Δprice; models of demand-price fall).
**Prescriptive:** optimize objective (profit/revenue/cost/time) → optimal solution; 1% = lakhs. Deterministic (demand known 5000) vs Stochastic (avg 5000 range 3200-6800). Uncertainty (imperfect knowledge) vs Risk (consequence×likelihood; Apple stock: own + fall = risk, not own = uncertain but no risk; $1M vs $1k, 1/5 vs 1/100).
**Validation 4:** 1) Conceptual (documented coverage, business/regulatory, risk appetite; poor risk model → bad clients → scrutiny). 2) System (integrate concept to business + execute; controls for gaps). 3) Data/Quality (risk-based; source accuracy; incomplete/inaccurate → fail to respond). 4) Process (governance/sustainability, accurate managed controlled output). Need resourced independent team (data/tech/products); gaps → timely remedy else criticism/fines. Excel ex: province dropdown valid list; wrong NY vs NS warns; ignore → validation flags.
**Evaluation:** Hold-Out large random 3 subsets (Train build, Validation tune/select – not all algorithms need, Test/unseen future; train≫test fit = overfit). k-fold limited data → k equal subsets, k models each leaving one as test; k=n = leave-one-out. Split Classif vs Regress.
> NOTE: Source provides limited detail on Classification vs Regression metrics – write headings + one line each.

## 7. Example
See sodium + TC + Apple + NS/NY above – reuse verbatim in exam.

## 8. Advantages
- Evidence-based; optimal (not just feasible); independent confidence; overfit guard.

## 9. Limitations / Disadvantages
- Errors/assumptions; simplification; resource-intensive validation.

## 10. Applications
- Lab QC, pricing, inventory, finance risk, Excel entry control.

## 11. Comparison Tables

|  | Deterministic | Stochastic |
|---|---|---|
| Input | Known 5000 | Uncertain 3200-6800 avg 5000 |
| Use | Simple plan | Realistic optimize |

|  | Hold-Out | k-fold |
|---|---|---|
| Method | Train/Valid/Test | k folds, leave-one-out |
| Benefit | Simple overfit check | Unbiased small data |

## 12. Important Exam Points
1. 5 hypothesis types. 2. Type I/II + teacher ex. 3. One vs two-tailed + α/2. 4. Sodium numbers 250/274/21/n7/t3.024/crit2.447/reject + 7 steps. 5. Inputs trio + TC=F+VQ + elasticity. 6. Objective/optimal + determ 5000 vs stoch 3200-6800 + Apple risk maths. 7. Validation def + independent + 4 elements + NS/NY. 8. Hold-Out 3 sets + overfit rule + k-fold + leave-one-out.

## 13. Quick Revision
H1/H0/Non/Dir/Stat; I=reject true, II=keep false; 1-tail 1-dir, 2-tail ≠; Na 250→274 t3.024>2.447 reject; TC=F+VQ; 5000 vs 3200-6800; Apple $1M> $1k; NS not NY; Train/Valid/Test vs k-fold.

## 14. Conclusion
Test with evidence, abstract with vars/assumptions, optimize under risk, validate independently, evaluate without overfitting.

---

## U1-Q7 – Interpretation, Deployment & Iteration

## 1. Introduction
Interpretation categorizes/manipulates/summarises for marketing/client strategy; Deployment/Iteration (lean/Agile trial-error) brings project closer to goal.

## 2. Definition
> **Interpretation:** reviewing data drawing meaningful conclusions via analytical approaches.
> **Deployment & Iteration:** building/refining/improving project/product/initiative; create-test-revise till satisfied.

## 3. Core Concept
Gather→Research→Sort/Filter→Conclude→Recommend; Qual (words→numbers, coding reusable) vs Quant (numbers: median/mean/std + 6 analyses).

## 4. Need / Objectives
- Understand numerical gathered/evaluated/presented data; expand user base; efficiency/collaboration/adaptability.

## 5. Architecture / Workflow / Process

```text
Interpret: Put together (neglect irrelevant) → Initial research/inputs → Sort/Filter → Conclusions → Recommendations
Qual sources: interviews/transcripts/open questionnaires/call centres/docs/audio-video/field notes
 → Content / Narrative / Discourse
Quant: Median/Mean/Std → Compare groups / Relationships / Test theories
 → Regression / Cohort / Predictive / Prescriptive / Conjoint / Cluster
Deploy-Iterate loop: Create → Test → Revise ↺ (parallel possible, not waterfall)
```

## 6. Detailed Explanation
**Qual interpretation:** categorical/words→numbers (texts slow/error-prone; define coding). Observations (time/activity/communication), Groups (collaborative discussion), Research docs (classify/split), Interviews (themes/topics/categories, targeted segmentation). Methods: Content (incl. thematic: words/concepts/themes→patterns), Narrative (experiences/language, customer viewpoints, case study), Discourse (political/cultural/power, expression in social settings, brand reaction why). Scope clarity decides routes (consumer sentiment vs academic survey).
**Quant:** Median (middle sorted, more descriptive than avg), Mean (arithmetic sum vs geometric product avg), Std (√variance; low≈near mean, high≈far). Uses: compare groups (car colour popularity), relationships, test theories (vaccine). 6 analyses: Regression (dependent vs independents, strength + future), Cohort (engagement over time, growth vs engagement), Predictive (ML/DL history→future patterns/challenges), Prescriptive (graph etc., scenarios+resources+past/present→course short→long term), Conjoint (customer value of attributes, real scenarios+stats+decision models), Cluster (distinct consumer/sales/behaviour groups, global similarity, no pre-split criteria/predictor – like factor).
**Iterative pros:** efficiency (faster trial-error), collaboration (no heavy specs), adaptability (tweak on learning), cost (min invest if scope changes), parallel (not waterfall-dependent, shorter timeline), risk (low-level each iteration), feedback (incremental user). **Cons:** scope creep (unexpected growth), inflexible requirements (change breaks flow), vague timelines (revise till satisfied, varying test lengths).

## 7. Example
 Unsold premium SKU: qual content analysis of reviews (theme price) + quant regression price vs sales + cluster premium buyers → recommend smaller pack → deploy pilot → iterate feedback lean.

## 8. Advantages
- Both stories + stats; continuous improvement; parallel speed.

## 9. Limitations / Disadvantages
- Qual subjective/time; Quant needs modelling; iteration scope/time risks.

## 10. Applications
- Marketing strategy, client expansion, product launch, UX.

## 11. Comparison Table – Qualitative vs Quantitative

| Feature | Qualitative | Quantitative |
|---|---|---|
| Data | Words; transcripts/questionnaires/call/docs/audio/field | Numbers; median/mean/std |
| Method | Content/Narrative/Discourse; observations/groups/research/interviews | Compare/relate/test; 6 analyses above |
| Output | Themes/narratives | Metrics/predictions |

## 12. Important Exam Points
1. 5 interpret steps. 2. Qual trio + 4 sources + 6 data forms. 3. Median/Mean/Std defs. 4. Quant 3 uses. 5. All 6 analyses one-liners. 6. Iterate def + lean/Agile + 7 pros + 3 cons.

## 13. Quick Revision
Gather→Research→Sort→Conclude→Recommend; Qual C-N-D; Quant M-M-SD + Reg/Coh/Pred/Presc/Conj/Clus; Iterate create-test-revise: 7 pros (effic/collab/adapt/cost/parallel/risk/feedback) 3 cons (creep/requirements/timelines).

## 14. Conclusion
Interpret words + numbers into recommendations, then deploy and lean-iterate to end goal with feedback control.

> Source: UNIT I NOTES.pdf. Additional explanation labelled where added.

---

# PART III – UNIT II: BUSINESS INTELLIGENCE

> Source: UNIT II NOTES.pdf unless marked otherwise.

## U2-Q8 – Data Warehouse in Detail

## 1. Introduction
DW is core of BI built for analysis/reporting – blend of technologies/components for strategic use; transforms data→timely information to make difference.

## 2. Definition
> **DW** is process for collecting/managing data from varied sources to provide meaningful insights; typically connects/analyzes heterogeneous business data; central repository merging multi-source info into one comprehensive DB; also called DSS / Executive Information System / MIS / BI Solution / Analytic Application / Data Warehouse.

## 3. Core Concept
Transactional + relational → process/transform/ingest → access via BI/SQL/spreadsheets.

## 4. Need / Objectives – Who needs DW?
Decision makers on mass data; customized complex multi-source processes; simple tech access; systematic decisions; fast performance on huge data for reports/grids/charts.

## 5. Architecture / Workflow / Process

```text
Sources (Transactional + Relational: Structured / Semi / Unstructured)
  ↓
Load Manager (Front: extraction + load + transform to prepare)
  ↓
Warehouse Manager (consistency, indexes/views, denormalization/aggregation, merge, archive/backup)
  ↓
Query Manager (Backend: direct tables, schedule execution)
  ↓
End-user Tools: 1 Reporting 2 Query 3 App dev 4 EIS 5 OLAP + mining
  (+ BI tools / SQL clients / spreadsheets)
```

## 6. Detailed Explanation
**Working:** flows from transactional/relational → processed/transformed/ingested → merged comprehensive DB.
**Types:** 1) Enterprise (centralized, enterprise decision support, unified organize, subject classify + access). 2) ODS (when neither DW nor OLTP meet reporting; real-time refresh; routine e.g. employee records). 3) Data Mart (subset for line of business sales/finance; independent collects direct).
**Components** as diagram. **Tools:** MarkLogic (integration + complex search docs/relations/metadata), Oracle (leading DB on-prem/cloud, CX efficiency), RedShift (simple cost-effective SQL on petabytes, query optimization).

## 7. Example
Bank: branch transactions + loans + market data → DW → manage desk resources + product performance + market research.

## 8. Advantages
- Quick single-place critical data; consistent cross-functional; ad-hoc reporting/query; reduced turnaround; single-place saves multi-source time; large historical → trends → predictions.

## 9. Limitations / Disadvantages
- Time-confusing creation/implementation; outdated quickly; difficult changes (types/ranges/schema/indexes/queries); too complex avg users; scope always increases despite PM.

## 10. Applications
- Airline (crew, route profitability, flyer promos); Banking (resources, research, product/ops); Healthcare (strategize/predict, treatment reports, insurance tie-in); Public (intelligence, tax/health records); Telecom (promos/sales/distribution).

## 11. Comparison Table – DW vs OLTP (support)

| DW | OLTP |
|---|---|
| Historical, subject-oriented, analysis | Current, application-oriented, transactions |
| BI/SQL access | App access |

## 12. Important Exam Points
1. Def + 6 aka names. 2. 3 data types. 3. 3 types E-O-M + ODS real-time + employee ex. 4. 3 managers Front/Management/Backend + 5 end-tools. 5. 5 sectors one-liners. 6. 5 adv + 5 disadv verbatim. 7. 3 tools one-liners. 8. Diagram mandatory.

## 13. Quick Revision
Central heterogeneous→transform→merge→BI. E-O-M. L-W-Q-E + R/Q/A/E/O. MarkLogic/Oracle/RedShift. 5 sectors A-B-H-P-T.

## 14. Conclusion
DW is strategic single truth enabling fast consistent historical analysis for fact-based decisions despite cost/complexity.

---

## U2-Q9 – Data Mart and Its Types

## 1. Introduction
Mart = departmental focused flexible small storage; subset maintained by single authority (finance/marketing).

## 2. Definition
> **Data Mart** is storage component concerned on specific department; subset of DW; focused only on particular function; single authority; small/flexible.

## 3. Core Concept
Give each function its fast small mart instead of huge DW.

## 4. Need / Objectives
- Dept focus; single authority; quick retrieval small volume; cinch design/maintain vs DW; reduced response; fast access.

## 5. Architecture / Workflow / Process

```text
Dependent (Top-down, big orgs):
External →(ETL)→ DW →(ETL)→ Mart

Independent (Bottom-up, small, cost-effective):
External → Mart → DW

Hybrid (1Path direct + 2Path dependent):
Operational →1Path→ Mart ←2Path← DW
```

## 6. Detailed Explanation
**Types** as diagram. **Features (8):** Subset (faster focused); Optimized query; Customizable; Self-contained (own tables/indexes/models → easy manage); Security (user/group control); Scalability (horizontal/vertical); BI integration (Tableau/PowerBI/QlikView viz/analyse); ETL populate (extract DW/lake → transform → load mart).

## 7. Example
Sales mart: region×product×revenue only → frequently accessed trend queries instant vs scanning enterprise DW.

## 8. Advantages
- Less time than DW; choice by cost/business; easy access; frequent queries → trend analysis.

## 9. Limitations / Disadvantages
- Only specific function not huge volume; too many marts cumbersome.

## 10. Applications
- Sales/finance/marketing dept analytics, trend dashboards.

## 11. Comparison Table – 3 Marts

| Type | Flow | Approach / Org |
|---|---|---|
| Dependent | DW→Mart | Top-down / big |
| Independent | Sources→Mart→DW | Bottom-up / small cost-effective |
| Hybrid | Operational/DW→Mart | 1Path+2Path |

## 12. Important Exam Points
1. Subset + single authority + small/flexible. 2. All 3 flows + top/bottom + big/small + 1Path/2Path. 3. Need 6 + Adv 4 + Disadv 2 + Features 8 (Tableau/PowerBI/Qlik + ETL).

## 13. Quick Revision
Dept subset. D(from DW top big) I(direct bottom small) H(both 1+2). Subset-Optim-Custom-Self-Sec-Scale-BI-ETL.

## 14. Conclusion
Marts deliver fast secure dept-level BI, chosen by cost/business, fed by ETL and visualized via modern BI.

---

## U2-Q10 – Data Warehouse vs Data Mart (Detailed Comparison)

## 1. Introduction
Both store analytical data but differ in scope/size/users/speed/cost – favourite 15-mark comparison.

## 2. Definition
Recap Q8 + Q9 definitions.

## 3. Core Concept
Enterprise comprehensive vs departmental focused.

## 4. Need / Objectives
- Choose enterprise truth vs fast dept agility.

## 5. Architecture / Workflow / Process

```text
Enterprise: Sources → ETL → DW (huge) → ETL → Marts (small) → BI
vs Independent: Sources → Marts → DW
```

## 6. Detailed Explanation
Use table dimensions; only source-supported + clearly labelled academic extension.

## 7. Example
Retail: DW all stores/years; Sales mart = south region last 6 months for reps.

## 8-10. Advantages/Limitations/Applications
- As Q8/Q9.

## 11. Comparison Table (exam-ready – write 10-12 rows)

| Dimension | Data Warehouse | Data Mart |
|---|---|---|
| Scope | Enterprise-wide all subjects | Single dept/function |
| Size | Huge (TB-PB), historical years | Small (MB-GB), focused months |
| Purpose | Enterprise decision support | Dept trend/queries |
| Users | Analysts, decision makers enterprise | Dept users, single authority |
| Data | Heterogeneous multi-source merged | Subset / filtered |
| Dept focus | All | One (sales/finance) |
| Query performance | Powerful but heavier | Very fast small volume |
| Implementation | Time-confusing, complex | Less time, cinch |
| Cost | High (big orgs) | Cost-effective (small / choice) |
| Maintenance | Complex, scope creep | Easy, but many marts cumbersome |
| Architecture | Top-down central | Top-down (Dep) / Bottom-up (Ind) / Both (Hybrid) |
| Example | Enterprise retail DW | Sales mart |

> Additional explanation: Size TB/GB figures are general academic context; source says huge vs small/fast.

## 12. Important Exam Points
1. Minimum 10 dimensions. 2. Include flows + cost + time + authority. 3. Cite Tableau/ETL difference.

## 13. Quick Revision
DW=big/enterprise/slow-build vs Mart=small/dept/fast; Dep-top-big, Ind-bottom-small.

## 14. Conclusion
DW = single enterprise truth; Mart = fast dept view – together they balance consistency and speed.

---

## U2-Q11 – Knowledge Management in Detail

## 1. Introduction
KM acquires/generates/accumulates/uses knowledge for competitive edge in globalized economy; Drucker: knowledge cannot be managed – need learning organization conditions for minds' knowledge.

## 2. Definition
> **KM** is process of acquiring, generating, accumulating and using knowledge for survival/growth/prosperity + competitive edge.

## 3. Core Concept
Systematic right knowledge→right people→right time; Explicit vs Tacit; continuous + top support → performance; IT supports not substitutes (Intranets/Lotus Notes/MS-Exchange infra for creativity/strategy).

## 4. Need / Objectives
- Design/implement corporate strategy; max returns from knowledge assets; survive global competition.

## 5. Architecture / Workflow / Process

```text
1 Needs (what for strategy)
  ↓
2 Assets (competitors/suppliers/govt/products/process/tech)
  ↓
3 Generation: (a) Acquisition via assets (products/tech/socio-econ-polit + raw→knowledge) + (b) Learning org (tacit→org, most important internal)
  ↓
4 Storage (repositories: online computer store of domain)
  ↓
5 Distribution (access collective)
  ↓
6 Utilization (embed products/processes/procedures/decisions; best in decision making + sharing conditions)
  ↓
7 Feedback (evaluate assets, impact on performance, betterment techniques)
```

## 6. Detailed Explanation
**Features (5):** systematic; explicit (visible lit/reports/patents/specs/customers/suppliers/competitors/rules/systems/policies) vs tacit/implicit (personal beliefs/values/perspectives/experience → need learning org); continuous (dynamic world, new + improve skills); top support (cultural+technical foundation); objective performance (sharpen edge).
**KM+IT diagram idea:** KM + IT → Corporate Strategy (IT infra enables human creativity, not outgrowth).

## 7. Example
Consulting firm: needs proposal knowledge → assets past projects/competitors → generate via debrief learning org → store portal repository → distribute → utilize in bids → feedback win-rate.

## 8. Advantages – Significance (5)
- Competitive edge (+IT strategy); Human relations (interaction asset); Efficiency (embed decisions → reduced costs ↑profits); Human capital (intellectual ↑, prevent depreciation); Goodwill (global success).

## 9. Limitations / Disadvantages
- Tacit hard to capture; needs continuous top/culture; IT alone fails.
> Additional explanation: General academic context.

## 10. Applications
- R&D, consulting, healthcare protocols, manufacturing lessons.

## 11. Comparison Table – Explicit vs Tacit

| Explicit | Tacit / Implicit |
|---|---|
| Visible lit/reports/patents/specs/rules/systems | Personal beliefs/values/perspectives/experience in minds |
| Embedded easily | Needs learning org sharing |
| Easy store/distribute | Hard capture |

## 12. Important Exam Points
1. Def + Drucker line. 2. 5 features + right triple. 3. Explicit vs Tacit examples. 4. IT not outgrowth + 3 tools. 5. 7 steps N-A-G-S-D-U-F in order with assets list. 6. Repository def. 7. 5 significances verbatim.

## 13. Quick Revision
Right→Right→Right; Explicit docs vs Tacit minds; IT infra not substitute; N-A-G-S-D-U-F; Edge-Relations-Efficiency-Capital-Goodwill.

## 14. Conclusion
KM via learning org + IT infra converts minds + documents into embedded decisions for edge/efficiency/goodwill.

---

## U2-Q12 – Types of Managerial Decisions

## 1. Introduction
Characteristics differ by level; novel→routine maps to senior→lower; project teams span.

## 2. Definition
> **Structured:** repetitive/routine, definite procedure, efficient. **Semi-structured:** only part clear-cut by accepted procedure. **Unstructured:** novel/important/nonroutine, no agreed procedure, needs judgment/evaluation/insights.

## 3. Core Concept
Lower = structured prevalent; Higher = unstructured common; Middle = mixed + unstructured components.

## 4. Need / Objectives
- Assign right system/level; handle teams' few-months-to-years tasks (new products/market entry/reorg/compensation = unstructured/semi).

## 5. Architecture / Workflow / Process

```text
Senior (CEO): Unstructured — partner Apple/Microsoft/Sony? (news/govt/industry + summaries + poll judgment)
  ↓
Middle: Semi — Minneapolis fulfillment decline? (enterprise/distribution report + interviews + external econ/sales)
  ↓
Operational/Rank-file: Structured — credit extend? (customer DB + risk/credit system, 1000s/day preprogrammed)
```

## 6. Detailed Explanation
Senior open evaluative insight multi-source + experience. Middle structured report + unstructured interviews/external. Rank-file routine preprogrammed. Teams small middle+operational+employees, cannot classify neatly by level.

## 7. Example
Music CEO distribution + Minneapolis decline + sales credit – reuse verbatim.

## 8-10. Advantages/Limitations/Applications
- Right info to right level; mixed reality needs iteration.
> Additional explanation: General academic context for advantages wording.

## 11. Comparison Table

| Type | Nature | Level | Example | Support hint |
|---|---|---|---|---|
| Structured | Repetitive definite | Lower/operational | Credit via DB | MIS |
| Semi | Part clear-cut | Middle | Minneapolis report+interviews | DSS |
| Unstructured | Novel nonroutine judgment | Senior | Apple/Microsoft/Sony partner | ESS/GDSS |

## 12. Important Exam Points
1. Three defs verbatim. 2. Level mapping. 3. All 3 examples verbatim (partner names, Minneapolis, credit DB). 4. Teams note.

## 13. Quick Revision
S(lower-routine-credit) Semi(middle-part-Minneapolis) U(senior-novel-Apple/MS/Sony).

## 14. Conclusion
Structure decides procedure vs judgment and thus system choice from MIS to ESS.

---

## U2-Q13 – Decision-Making Process (Simon's Model)

## 1. Introduction
Simon (1960) 4 stages logical order but real makers circle back iteratively to workable solution.

## 2. Definition
> **Intelligence → Design → Choice → Implementation.**

## 3. Core Concept
Discover why/where/effects → explore alternatives → choose optimal → make work + monitor; loop on failure.

## 4. Need / Objectives
- Diagnose failure stage (incentive fails → revisit design/intelligence: product/support causes).

## 5. Architecture / Workflow / Process

```text
Intelligence (MIS exceptions: discover/identify/understand why/where/effects)
  ↓
Design (DSS modeling: identify/explore solutions, quick options)
  ↓
Choice (DSS extensive + GDSS electronic group discuss/choose optimal)
  ↓
Implementation (MIS routine + project PC SW: make work + monitor)
  ↓
↺ Feedback to Design/Choice/Intelligence if not working (NOT linear)
```

## 6. Detailed Explanation
Each stage + system as diagram. Real-world non-linear: implementing → discover not working → repeat design/choice/intelligence. Ex: declining sales → incentive system → no lift → investigate product/support etc. – incentive cannot solve.

## 7. Example
Same sales-incentive story – memorize.

## 8-10. Advantages/Limitations/Applications
- Clear stage-tool mapping; learning via iteration.
> Source: UNIT II NOTES.pdf.

## 11. Comparison Table – Stage vs System

| Stage | Activity | System |
|---|---|---|
| Intelligence | Discover problems | MIS exceptions |
| Design | Explore alternatives | DSS modeling |
| Choice | Choose optimal | DSS + GDSS |
| Implementation | Make work/monitor | MIS routine + project SW |

## 12. Important Exam Points
1. Simon 1960 + 4 names order. 2. One-liner each + why/where/effects. 3. System mapping I-MIS D-DSS C-DSS/GDSS I-MIS/project. 4. Iterative + incentive ex. 5. Mnemonic I-D-C-I.

## 13. Quick Revision
I(MIS why/where)→D(DSS explore)→C(DSS/GDSS optimal)→I(MIS monitor) ↺ incentive fail→revisit.

## 14. Conclusion
Simon gives backbone; MIS/DSS/GDSS enable each stage; iteration ensures workability.

---

## U2-Q14 – Decision Support Systems (MIS/DSS/ESS/GDSS)

## 1. Introduction
Four kinds support different levels; originated 1960s MIS paper → 1970s DSS standalone → 1980s ESS expensive custom → now client/server/Internet/Web/intranets.

## 2. Definition
> **MIS:** routine reports/summaries of transaction-level data to middle/operational for structured/semi.
> **DSS:** analytical models + operational data + interactive queries/analysis for middle semi-structured.
> **ESS:** external (news/stock/industry) + high-level firm summaries for C-level primarily unstructured profitability/success; uses Balanced Scorecard (Financial/business process/customer/learning-growth + KPIs) to operationalize strategy.
> **GDSS:** group electronic environment (conference HW/SW) for collective unstructured/semi; simultaneous contribution → larger meetings + productivity.

## 3. Core Concept
Match level–decision–system; Scorecard focuses C-level on what really affects profit.

## 4. Need / Objectives
- Profitability focus; measurable outcomes; simultaneous group productivity.

## 5. Architecture / Workflow / Process

```text
Transaction data → MIS (routine middle) | DSS (models middle) | ESS (Scorecard FBCL senior) | GDSS (conference group)
Trends: enterprise data → broaden rights → intranets/portals → personalization → extranets/collab → team web tools (borrow GDSS brainstorm/decision)
```

## 6. Detailed Explanation
Each system + Scorecard 4 dims + KPIs + history + 6 trends: 1) Detailed enterprise-wide current accurate + desktop analytic/viz. 2) Broaden rights → reduce hierarchy → lower authority. 3) Intranets/portals global + near-real-time. 4) Personalization filter irrelevant → faster. 5) Extranets suppliers/logistics access + collaborate. 6) Team web intranet/extranet brainstorm/decision.

## 7. Example
MIS monthly fulfillment; DSS pricing what-if; ESS CEO profitability dashboard; GDSS board e-vote partner.

## 8-10. Advantages/Limitations/Applications
- Right info right level; personalization speed; collaboration.
> Additional explanation: General academic context for wording.

## 11. Comparison Table

|  | MIS | DSS | ESS | GDSS |
|---|---|---|---|---|
| Level | Middle/operational | Middle | Senior/C-level | Group/team |
| Decision | Structured/semi | Semi | Unstructured | Unstructured/semi group |
| Input | Transaction summaries | Models+ops+interactive | External + high summaries | Electronic collective |
| Method | Routine reports | Modeling | Scorecard FBCL + KPI | Conference HW/SW simultaneous |
| Example | Order report | Forecast model | Profit dashboard | E-brainstorm vote |

## 12. Important Exam Points
1. Four defs verbatim. 2. Scorecard name + 4 dims + KPI + C-level profit line. 3. GDSS simultaneous + productivity. 4. History 60s/70s/80s + now trio. 5. All 6 trends one-liners.

## 13. Quick Revision
M(routine) D(models) E(senior+FBCL) G(group simultaneous); 60-70-80→Web; 6 trends data-rights-intranet-personal-extranet-team.

## 14. Conclusion
Layered MIS→GDSS covers operational→strategic + individual→group, now unified by Web/intranets/portals.

---

## U2-Q15 – Business Intelligence in Detail

## 1. Introduction
BI combines BA + mining + viz + tools/infra + best practices for data-driven decisions; modern = comprehensive view → change, eliminate inefficiencies, adapt to market/supply; replaces assumptions/gut with historical facts; impacts strategic/tactical/operational.

## 2. Definition
> **BI** is set of processes/architectures/technologies converting raw into meaningful profitable actions; suite of SW/services transforming data into actionable intelligence/knowledge; tools perform analysis → reports/summaries/dashboards/maps/graphs/charts with detailed nature of business.

## 3. Core Concept
Self-service + governed trusted data + speed to insight on trusted platforms via empowered users.

## 4. Need / Objectives – Why important?
Measurement (KPI historic + benchmarks); trends/problems spotting; viz quality → decision quality; SME + enterprise both.

## 5. Architecture / Workflow / Process

```text
1) Extract Raw (heterogeneous corporate DBs, multi-system)
  ↓
2) Clean/Transform → Warehouse (link tables, form cubes)
  ↓
3) BI Query/Ad-hoc/Analysis → Reports/Dashboards/Maps/Graphs
```

## 6. Detailed Explanation
**Examples (memorize):** OLTP add line / change price → BI did it ↑revenue?; ad change / ↑radio budget → BI new clients?; OLTP credit↑ / salary change → OLAP can profile support higher price?; Hotel occupancy/room rate/revenue per room + market share/surveys → competitive position + year/month/day trends → discounts; Bank branch BI → most profitable + who to work on; frees IT from reports + richer dept data.
**4 users:** Professional Analyst (statistician drill deep → unique strategies); IT (maintain infra); Head/CEO (profit via efficiency); Business casual (dashboards predefined) vs power (complex sets).
**5 tools:** Spreadsheets (Excel/Google most used); Reporting (organize/filter/display); Viz (translate to appealing graphics); Mining (AI/ML/stats patterns); OLAP (multi-angle business perspectives).

## 7. Example
See hotel + bank above.

## 8. Advantages (6)
- Productivity single-click saves time/resources; Visibility needs attention; Accountability ownership vs goals; Bird's eye dashboards/scorecards; Streamline automate (predictive/modeling/benchmark); Easy democratized non-technical analytics many hands.

## 9. Limitations / Disadvantages (4)
- Cost small/medium + routine transactions expensive; Complexity warehouse rigidity; Limited rich-firm buying competence, unaffordable SME; Time 1.5 yr warehouse.

## 10. Applications
- Product pricing, ad ROI, customer profiling, hospitality revenue, branch profitability.

## 11. Comparison Table – BI vs Gut

| BI fact-based historical | Gut assumption |
|---|---|
| KPI/dashboards/predictive | Intuition only |

## 12. Important Exam Points
1. Combine + modern + set/suite defs. 2. 3 steps Extract-Clean(Query cubes)-Query. 3. 3 OLTP→BI pairs + hotel + bank. 4. 4 users + casual/power diff. 5. 5 tools. 6. 6 adv + 4 disadv (cost/1.5yr). 7. Strategic/tactical/operational line.

## 13. Quick Revision
BA+mine+viz+tools+best → E-C-Q (cubes) → reports/dash. Users A-I-H-B(casual/power). Tools S-R-V-M-O. 6 adv 4 disadv (cost+1.5yr).

## 14. Conclusion
BI is actionable front-end of warehouse delivering single-click bird's eye + predictive power for profitable fact-based management.

---

## U2-Q16 – OLAP, Analytic Functions & Association Rule Mining

## 1. Introduction
OLAP extracts/queries from different POV for trends/financial/sales/budgeting (beach balls Florida July vs Sept vs other Florida products). Cubes pre-summarized → drastically faster than relational. Association finds market-basket co-occurrence (not causality). Analytic functions give per-row windowed insight.

## 2. Definition
> **OLAP** is computing method enabling easy selective extract/query from different POV.
> **Association rule X→Y** is implication from frequent itemsets (support ≥ threshold).
> **Analytic function** is DB function performing analytical task returning per-row calc from partitioned/ordered group (rank, moving sum/avg, same info different contexts, relative diffs).

## 3. Core Concept
Sources→warehouse→cleanse→cubes [dimensions (customers/region/time) from dimensional tables; members (names/countries/months) hierarchical; pre-summarized] → query. Rules via Support/Confidence/Lift. Windows via OVER(PARTITION/ORDER/ROW-RANGE).

## 4. Need / Objectives
- Multi-angle fast analysis; layout/cross-sell/promo stats; ranking/running totals without collapsing rows.

## 5. Architecture / Workflow / Process

```text
OLAP layers: Source (raw) → Access (access source) → Engine (aggregate/reports) → Front-end (UI/viz)
Standalone or Integrated; MOLAP/ROLAP/HOLAP custom.
Cube: Dimensions × Members (hierarchical) → Measure (fact intersection e.g. Eastern price-filtered sales)
Rules: Transactions → Support → Frequent → X→Y → S/C/L → Layout
Analytic: Function OVER ([PARTITION] [ORDER] [ROW/RANGE])
```

## 6. Detailed Explanation
**Types (4):** 1) ROLAP (multidim on relational via SQL, extensive detailed but slow; between backend-frontend; aggregation navigation + DBMS optimize + tools/services). 2) MOLAP (array multidim hypercube precalc fast; two-level dense/sparse). 3) HOLAP (ROLAP scalability + MOLAP speed; large detail + aggregations MOLAP). 4) Specialized SQL (advanced star/snowflake read-only).
**Ops (5):** Drill-down (down hierarchy years→months); Roll-up (summarize NY/CA/London/Tokyo→US/UK/Japan, less detail); Slice (2D e.g. products×cities for month); Dice (smaller subcube multi-filter); Pivot (rotate X product/Y location/Z time → X location/Y time/Z product).
**Association:** Table TID 1 Bread-Milk, 2 Bread-Diaper-Beer-Eggs, 3 Milk-Diaper-Beer-Coke (+4 Bread-Milk-Diaper-Beer, 5 Bread-Milk-Diaper-Coke per PDF extended). Support count frequency; Frequent ≥ threshold; Support=(X+Y)/total (fraction both); Confidence=Supp(XY)/Supp(X) (Y in X transactions); Lift=Conf/Supp(Y) (÷ expected if independent; ~1 as expected, >1 more, <1 less; greater = stronger). Ex {Milk,Diaper}→{Beer} s=2/5=0.4 c=2/3=0.67 l=0.4/(0.6*0.6)=1.11 positive useful. Use bar-code supermarkets layouts/cross-sell/promos.
**Analytic syntax/clauses:** `Function(args) OVER ([PARTITION BY][ORDER BY][ROW|RANGE])` – Function calc; OVER signals analytic + defines data; PARTITION grouping; ORDER order; ROW/RANGE window. Functions: Aggregation SUM/COUNT/AVG/STDDEV/MEDIAN/VARIANCE + Order RANK/PERCENT_RANK/DENSE_RANK/LEAD/LAG/FIRST_VALUE/ROW_NUMBER.
**Analytic examples (memorize tables):** 1) COUNT PARTITION dept → Marketing 2, Sales 3 per row. 2) RANK ORDER salary → 3000 rank1 … 7200 rank5. 3) SUM ORDER ROWS unbounded preceding→current → 3000/8000/14000/21000/28200 running. 4) RANK PARTITION dept ORDER salary → Mkt 5000 r1/7200 r2, Sales 3000 r1/5000 r2/7000 r3. 5) SUM PARTITION+ORDER+ROWS → Mkt 5000/12200, Sales 3000/8000/15000.
**Math analytic (general academic context, not BI core):** locally convergent power series; Real (real coeffs neighbourhood) vs Complex (=holomorphic, complex differentiable); properties: uniform limits analytic; sums/products/composites analytic; 1/z analytic; bounded entire constant; nonconstant polynomial has root; |f| no max inside; zeros isolated unless identically zero; integrals primitives exist, closed-curve zero, winding formula. Mark as enrichment only.
> NOTE: Supplied source provides OLAP ops + analytic SQL examples in detail; math-analytic properties are general academic context beyond BI syllabus core.

## 7. Example
Beach-ball July Florida slice → roll US → drill months → pivot time×product; Milk-Diaper→Beer bundle; RANK salesmen per dept + running dept sales.

## 8. Advantages
- Fast pre-sum multi-POV; pattern discovery; row-level ranking without GROUP BY collapse.

## 9. Limitations / Disadvantages
- Cube build cost; sparse handling; needs ETL; window syntax complexity.
> Additional explanation: General academic context.

## 10. Applications
- Trends/financial/sales/budgeting; supermarket layouts; sales leaderboards.

## 11. Comparison Table – ROLAP vs MOLAP vs HOLAP

|  | ROLAP | MOLAP | HOLAP |
|---|---|---|---|
| Store | Relational SQL | Array hypercube precalc | Both |
| Speed | Slow detailed extensive | Fast | Balanced |
| Use | Huge detail | Dense/sparse fast | Large + agg |

## 12. Important Exam Points
1. Beach-ball ex. 2. Layers S-A-E-F. 3. 4 types one-liners. 4. 5 ops + hierarchy/city/month/axes examples. 5. Measure = fact intersection. 6. S/C/L formulas + 0.4/0.67/1.11 + lift interpretation + not causality. 7. OVER syntax + 3 clauses + 13 functions + 5 tables numbers.

## 13. Quick Revision
Cube Dim+Members+Pre-sum; R-slow-SQL M-fast-cube H-both +Specialized star; D(down) R(up) S(2D) D(sub) P(rotate); ARM S=XY/N C=Sxy/Sx L=C/Sy 0.4/0.67/1.11>1 good; Analytic OVER(P-O-R) RANK/SUM running 3k→28.2k.

## 14. Conclusion
OLAP cubes → instant angles, rules → basket patterns, analytic windows → per-row ranks/totals – together BI's full analytical power.

> Source: UNIT II NOTES.pdf. Math-analytic part = Additional explanation: General academic context.

---

# PART IV – MASTER EXAM PREPARATION

## Master Definitions – Important Definitions

1. **Analytics** – Body of knowledge (stats/maths/OR/AI-ML-DL/ETL/management) for decisions. 2. **Data Science** – Interdisciplinary amalgamation (manipulation/viz/stats/ML); scientist = magician. 3. **Data Manipulation** – Organizing via DML to readable for consistency/usability/forecasting/cleansing. 4. **Data Visualization** – Raw→graphic for correlations/patterns (8 charts). 5. **Statistical Analysis** – Samples→patterns (summarize/mean/spread/predict/test). 6. **BA Lifecycle** – 6 ever-improving loop Identify→…→Update + ROI/DB. 7. **Descriptive** – What happened (80%, Excel/MATLAB/SPSS/STATA). 8. **Diagnostic** – Why (drill/discovery/correlations, limited actionable, PCA). 9. **Predictive** – What will (probabilities, RF/SVM, Python/R, sentiment). 10. **Prescriptive** – What to do (feedback/optimization, GPS, frontier/budding). 11. **Data Warehouse** – Central heterogeneous→comprehensive for BI; aka DSS/ESS/MIS/BI/Analytic App. 12. **Data Mart** – Dept subset, single authority, small/flexible. 13. **ETL** – Extract→Transform→Load (DW/mart). 14. **Knowledge Management** – Acquire/generate/accumulate/use for edge; Drucker learning org. 15. **Explicit** – Visible docs/rules/systems. 16. **Tacit** – Personal beliefs/values/experience in minds. 17. **Structured Decision** – Repetitive definite, lower, credit DB. 18. **Semi-structured** – Part clear-cut, middle, Minneapolis report+interviews. 19. **Unstructured** – Novel nonroutine judgment, senior, Apple/MS/Sony. 20. **MIS** – Routine transaction summaries middle/operational. 21. **DSS** – Models+ops+interactive middle semi. 22. **ESS** – External+high summaries C-level + Scorecard FBCL/KPI. 23. **GDSS** – Group electronic conference simultaneous. 24. **BI** – Processes/arch/tech raw→profitable actions; BA+mine+viz+tools+best. 25. **OLAP** – Multi-POV cube query (Drill/Roll/Slice/Dice/Pivot). 26. **Analytic Functions** – `OVER(PARTITION/ORDER/ROW-RANGE)` RANK/SUM etc. 27. **KPI** – Quantifiable benchmark (ROI, share). 28. **ODS** – Real-time operational store (e.g. employees) when DW/OLTP insufficient. 29. **Balanced Scorecard** – Strategy via Financial/Process/Customer/Learning + KPI. 30. **Support/Confidence/Lift** – S=XY/N, C=Sxy/Sx, L=C/Sy (>1 good).

## Master Comparison Tables

### BA vs Data Science
| Aspect | BA | DS |
|---|---|---|
| Goal | Business decisions/ROI | Knowledge/models/products |
| Focus | Structured dashboards | Structured+unstructured ML |
| Tools | Excel/SQL/PowerBI | Python/R/Spark |
| User | Managers | Scientists |

### Descriptive vs Diagnostic vs Predictive vs Prescriptive
See U1-Q4 table – memorize Q/Technique/Tool/Hook.

### Data Warehouse vs Data Mart
See U2-Q10 12-row table – memorize Scope/Size/Users/Cost/Time/Arch.

### Dependent vs Independent vs Hybrid Mart
| Dep (DW→Mart top big) | Ind (Sources→Mart→DW bottom small cost-eff) | Hybrid (both 1Path+2Path) |

### Structured vs Semi vs Unstructured
| S routine/lower/credit/MIS | Semi part/middle/Minneapolis/DSS | U novel/senior/Apple/ESS/GDSS |

### MIS vs DSS vs ESS vs GDSS
| MIS routine middle | DSS models middle semi | ESS senior external Scorecard | GDSS group conference simultaneous |

### Explicit vs Tacit Knowledge
| Explicit visible docs | Tacit minds beliefs – needs learning org |

## Important Workflows – Exam-Drawable

```text
W1 Lifecycle: Identify→Explore→Analyse→Predict→Decide→Optimize↺(ROI/DB)
W2 BA Process: B-Frame→A-Frame→Data→Method→Deploy(expected vs real)
W3 DW: Sources(S/S/S)→Load→Warehouse→Query→Tools(R/Q/A/E/O)
W4 ETL: Extract→Transform(clean/map/stand)→Load
W5 Mart: Dep DW→Mart / Ind Mart→DW / Hyb both
W6 KM: Needs→Assets→Generation→Storage→Distribution→Utilization→Feedback
W7 Simon: Intelligence(MIS)→Design(DSS)→Choice(DSS/GDSS)→Implementation(MIS)↺
W8 BI: Extract→Clean/Warehouse(cubes)→Query/Ad-hoc
W9 OLAP: Source→Access→Engine(Dim/Members/Pre-sum)→Front-end
W10 ARM: Transactions→Support→Frequent→X→Y→S/C/L→Layout
W11 Analytic: Function OVER(PARTITION→ORDER→ROW/RANGE)
```

## Important Diagrams to Practice

1. **BA Lifecycle loop** – 6 boxes circle; supports Q1/Q3; draw clockwise + ROI arrow. 2. **4 Analytics pyramid** – Desc base → Presc apex; supports Q4; label What/Why/Will/Do + tools. 3. **DW architecture** – Sources→L→W→Q→Tools; supports Q8; label Front/Backend + 5 tools. 4. **Mart 3 flows** – 3 mini diagrams; supports Q9/Q10; label top/bottom/1Path. 5. **KM 7 chain** – 7 boxes; supports Q11; annotate assets + repository. 6. **Decision pyramid** – Lower-S/Middle-Semi/Senior-U; supports Q12; add examples. 7. **Simon I-D-C-I + feedback** – 4 boxes + return arrows; supports Q13; add systems. 8. **MIS/DSS/ESS/GDSS + Scorecard FBCL** – 4 columns; supports Q14. 9. **BI 3 steps** – E-C-Q; supports Q15; add hotel/bank. 10. **OLAP cube + ops** – cube axes Product/Region/Time; supports Q16; show Drill↓ Roll↑ Slice Dice Pivot. 11. **OVER window** – table before/after running sum; supports Q16.

## Potential 15-Mark Questions

| # | Potential 15-mark question (High-priority preparation topic, not guaranteed) | Priority | Diagram | Keys |
|---|---|---|---|---|
| 1 | Lifecycle 6 steps + diagram + example | VERY HIGH | W1 | outliers/new vars/pivot/what-if/ROI/DB |
| 2 | Four types + comparison + tools | VERY HIGH | Pyramid | 80%/limited/prob/GPS/frontier |
| 3 | Analytics + Data Science + compare | VERY HIGH | 6-step driven | stats/OR/ETL/4-part/magician |
| 4 | BA Process 5 steps detail | VERY HIGH | W2 | expected vs real |
| 5 | Visualization 8 charts (def/when/ex) | VERY HIGH | BI pipeline | GA/ERP/CRM/SCM |
| 6 | Manipulation/Preparation importance | HIGH | A-E-C-T | A/T/R, mask/pivot/agg |
| 7 | Statistical Analysis importance | HIGH | – | mean/spread/test + 5 uses |
| 8 | Data Warehouse detail + arch + tools + pros/cons | VERY HIGH | W3 | E-O-M, L-W-Q-E, MarkLogic/Oracle/RedShift |
| 9 | Data Mart 3 types + need/feat/ETL/BI | VERY HIGH | W5 | top/bottom/1Path, Tableau |
| 10 | DW vs Mart comparison (10+ dims) | VERY HIGH | W3+W5 | scope/size/cost/time |
| 11 | KM detail + Explicit/Tacit + 7 steps + significance | VERY HIGH | W6 | Drucker, Intranets, N-A-G-S-D-U-F |
| 12 | Decision types × levels + examples | VERY HIGH | Pyramid | credit/Minneapolis/Apple |
| 13 | Simon I-D-C-I + MIS/DSS/GDSS support + iterative why | VERY HIGH | W7 | 1960, incentive ex |
| 14 | MIS/DSS/ESS/GDSS + levels + Scorecard + trends | VERY HIGH | Table | FBCL, 60s/70s/80s, 6 trends |
| 15 | BI detail + steps + users/tools + examples + pros/cons | VERY HIGH | W8 | E-C-Q, hotel/bank, 1.5yr |
| 16 | OLAP + 5 ops + types + analytic OVER + ARM S/C/L (extract every op present; do not invent) | VERY HIGH | Cube + OVER | beach-ball, 0.4/0.67/1.11, 3k→28k |

## Potential 5-Mark Questions

1. Lifecycle 6 steps – list + retail arrow. 2. 4 types table + 1 ex each. 3. BA vs DS 4 rows. 4. 8 charts when-to-use. 5. Prep A-E-C-T + A/T/R. 6. H0/H1/Type I-II + teacher ex. 7. Sodium t 3.024>2.447 decision. 8. TC=F+VQ + determ/stoch. 9. Validation 4 + NS/NY. 10. Hold-Out vs k-fold. 11. DW components L-W-Q-E. 12. DW pros-cons 3+3. 13. Mart 3 flows. 14. DW vs Mart 5 rows. 15. KM 7 steps + Drucker. 16. Decisions 3 + examples. 17. Simon 4 + systems. 18. MIS/DSS/ESS/GDSS 1-line + Scorecard. 19. BI E-C-Q + users/tools. 20. OLAP 5 ops + R/M/H + S/C/L formulas + OVER syntax.

> Key points expected: definition 1M + 4 points 3M + example/diagram 1M.

## Important 2-Mark / Short-Answer Questions

Q: Expand KPI/ETL/ODS/OLAP/MIS/DSS/ESS/GDSS? A: Key Performance Indicators; Extract-Transform-Load; Operational Data Store; Online Analytical Processing; Management/Decision/Executive/Group Decision Support. Q: Analytics? A: Stats/maths/OR/AI/ETL body for decisions. Q: DS 4 parts? A: Manip/viz/stats/ML. Q: Primary vs Secondary? A: Own vs existing/partner/vendor. Q: Train/Validation? A: Learn vs select best. Q: DML? A: Add/delete/alter language. Q: 8 charts? A: Bar/Pie/Line/Box/Scatter/Radar/Dot/Funnel. Q: Bar vs Pie? A: Compare vs parts-whole. Q: Box shows? A: Min/max/median/Q1/Q3 + outliers. Q: Funnel? A: Stages narrowing %. Q: BI sources? A: GA/ERP/CRM/SCM. Q: Mean/median/std? A: Avg / middle / √variance spread. Q: 5 process steps? A: B-Frame/A-Frame/Data/Method/Deploy. Q: 6 lifecycle? A: Identify/Explore/Analyse/Predict/Decide/Optimize. Q: Outlier why remove? A: Heavy accuracy impact. Q: Descriptive %? A: 80%. Q: Desc tools? A: Excel/MATLAB/SPSS/STATA. Q: Diagnostic limit? A: Limited actionable backward. Q: Predictive tools? A: Python/R/RapidMiner + RF/SVM. Q: Prescriptive ex? A: Cab GPS + recommenders; frontier/budding. Q: H0/H1? A: No relation vs relationship. Q: Type I/II teacher? A: Fail good / pass weak. Q: t crit sodium? A: 3.024>2.447 reject. Q: TC=? A: F+VQ. Q: Determ vs Stoch demand? A: 5000 vs 3200-6800. Q: Uncertainty vs Risk? A: Unknown vs consequence×likelihood (Apple). Q: Validation by whom? A: Independents not owners. Q: 4 validation? A: Conceptual/System/Data/Process. Q: Excel province? A: NS valid NY warn. Q: Hold-Out 3? A: Train/Valid/Test; train≫test=overfit. Q: k=n? A: Leave-one-out. Q: Qual trio? A: Content/Narrative/Discourse. Q: Quant 6? A: Regression/Cohort/Predictive/Prescriptive/Conjoint/Cluster. Q: Iterate pros 3? A: Efficiency/collab/adapt (+cost/parallel/risk/feedback). Q: Cons 3? A: Creep/requirements/timelines. Q: DW aka? A: DSS/ESS/MIS/BI/Analytic App. Q: DW 3 types? A: Enterprise/ODS/Mart. Q: Load/Warehouse/Query? A: Front extract / manage consistency/index / backend queries. Q: End tools 5? A: Reporting/Query/App/EIS/OLAP-mining. Q: DW tools 3? A: MarkLogic/Oracle/RedShift. Q: Mart 3? A: Dep top big / Ind bottom small / Hybrid 1+2Path. Q: Mart features 3? A: Subset/optim/BI Tableau + ETL. Q: KM triple? A: Right knowledge→right people→right time. Q: Explicit ex? A: Reports/patents/rules. Q: Tacit ex? A: Beliefs/experience. Q: KM IT tools 3? A: Intranets/Lotus/MS-Exchange (not outgrowth). Q: KM 7? A: Needs-Assets-Generation-Storage-Distribution-Utilization-Feedback. Q: Repository? A: Online domain store. Q: KM significance 3? A: Edge/efficiency/goodwill (+relations/capital). Q: Structured ex? A: Credit DB lower. Q: Semi ex? A: Minneapolis middle. Q: Unstructured ex? A: Apple partner senior. Q: Simon 4? A: Intelligence/Design/Choice/Implementation (1960). Q: I/D/C/I systems? A: MIS/DSS/DSS+GDSS/MIS+project. Q: Iterative why? A: Fail → revisit (incentive). Q: Scorecard 4? A: Financial/Process/Customer/Learning + KPI. Q: GDSS key? A: Simultaneous conference productivity. Q: 60s/70s/80s? A: MIS paper/DSS standalone/ESS custom. Q: BI 3 steps? A: Extract→Warehouse(cubes)→Query. Q: BI users 4? A: Analyst/IT/Head/Business casual-power. Q: BI tools 5? A: Spreadsheet/Reporting/Viz/Mining/OLAP. Q: BI time/cost? A: 1.5yr, SME costly. Q: OLAP layers 4? A: Source/Access/Engine/Front-end. Q: R/M/H? A: Relational slow / Cube fast / Both. Q: Drill/Roll/Slice/Dice/Pivot? A: Down years→months / Up NY→US / 2D month / subcube / rotate axes. Q: Beach-ball? A: Florida July vs Sept. Q: S/C/L? A: XY/N; Sxy/Sx; C/Sy; 0.4/0.67/1.11>1 good; not causality. Q: OVER clauses? A: PARTITION grouping / ORDER order / ROW-RANGE window. Q: Functions 4? A: RANK/SUM/COUNT/AVG (+13 list). Q: Running sum last? A: 28200; dept Mkt 12200 Sales 15000.

## Viva and Conceptual Questions

Q: Why prep important? A: Analysis only as good as prep; poor amplified; A/T/R trust. Q: Why viz? A: Correlations/patterns in split second; audience-specific. Q: Desc vs Pred? A: Past summary (80% Excel) vs future probabilities (RF Python). Q: Presc vs Pred? A: Pred forecasts p; Presc recommends + feedback/optimization (GPS). Q: Why DW? A: Single consistent historical fast multi-source for reports/charts. Q: Why mart faster? A: Small subset focused + optimized + single authority. Q: Tacit vs Explicit? A: Minds beliefs vs docs; learning org needed. Q: Why structured lower? A: Repetitive definite DB-programmable; senior novel judgment. Q: DSS purpose? A: Model + interactive middle semi what-if. Q: DSS vs ESS? A: Middle models semi vs C-level external Scorecard unstructured. Q: Iterative why? A: Solution fails → revisit design/intelligence (incentive→product causes). Q: BI role? A: Fact vs gut strategic/tactical/operational via E-C-Q dashboards. Q: Why ETL? A: Heterogeneous→clean unified→warehouse/cubes for BI/OLAP. Q: H0 vs H1? A: No effect vs relationship; I reject true, II keep false. Q: Determ vs Stoch? A: Known 5000 plan vs uncertain 3200-6800 optimize. Q: Hold-Out vs k-fold? A: Large split vs small k models/leave-one-out overfit guard. Q: Qual vs Quant? A: Words themes (C-N-D) vs numbers (M-M-SD +6 analyses). Q: Agile pros/cons? A: 7 pros vs creep/requirements/timelines. Q: ROLAP vs MOLAP? A: SQL detailed slow vs cube precalc fast; HOLAP both.

## Case Study / Application-Based Questions

**C1 Retail sales drop (Desc/Diag/Pred/Presc):** Business = gap 2-day vs 5-day; Type = Diag why + Presc what to do; Data = POS transactional + surveys + online pixels; Prep = dedup/mask/pivot; Viz = line trend + bar region + funnel checkout; DSS = pricing model; DW/Mart = enterprise DW + sales mart; Approach = drill Minneapolis + correlate delay → predict churn RF → optimize discount/route simulation. **C2 Bank churn (Predict + KM):** H0/H1 attrition, RF logistic, Hold-Out; capture RM tacit to repository; ESS Scorecard monitor. **C3 Hospital (DW + DSS):** ODS live beds + DW history + pharmacy mart ETL; DSS roster what-if; OLAP slice dept/time; Presc reorder. **C4 E-com funnel 100k→2k (Funnel + ARM):** slice device/month, Dice subcube, Milk-Diaper→Beer S/C/L bundle, pivot view; BI radio-budget style ROI. **C5 Supply chain (Process + Iterate):** B-Frame late → A-Frame lead-time → clean GPS/ERP → tree vs regression → deploy expected vs real → iterate lean; ROI + ever-improving DB.
> Do not introduce outside-syllabus concepts; all above map to PDF terms.

---

# PART V – LAST-MINUTE REVISION & EXAM STRATEGY

## Semester Exam Strategy

**Before exam (3-day):** D3 Unit I lifecycles + 8 charts + sodium/TC numbers; D2 Unit II DW/Mart/KM/Simon/MIS-BI; D1 OLAP ops + S/C/L calc + OVER queries + write 4×15M timed.
**One-day:** Tables (7) ×2 read → diagrams (11) draw once → 2-marks rapid fire → 5 cases. **One-hour:** Only LMR sheet + mnemonics + formulas; no new topic.
**15-mark strategy (18 min):** Def box (2M) + Diagram (3M) + Steps/tables underlined (7M) + Example/tools/pros-cons (4M) + Conclusion (1M). Order VERY HIGH first. **Score well:** headings/subheadings, bold keywords, diagram + table per answer, one business example, 5-10 exam points included, conclude 2 lines; attempt all; draw neat hand-reproducible boxes.

## Last-Minute Revision Sheet – Ultra-Concise

```text
U1: Analytics=Stats/Maths/OR/AI/ETL; DS=Manip/Viz/Stats/ML magician
Driven 6: Problem→Sources(P/S)→Preprocess→Split→Build→Implement
BI pipe: Define→GA/ERP/CRM/SCM→Stage clean/map/stand→Warehouse→Chart
8: Bar compare | Pie whole | Line time | Box min/max/med/Q+outlier | Scatter XY | Radar multi | Dot map | Funnel stages%
Stats: summarize/mean/spread/predict/test; uses staff/trends/lines/audits/regions
Process 5: B-Frame→A-Frame→Data→Method→Deploy(expected vs real reiterate)
Life 6: Identify→Explore(missing/outlier/new vars/series)→Analyse(pivot/slice/corr)→Predict(tree/what-if)→Decide→Optimize(ROI/DB)
4A: Desc What 80% Excel | Diag Why limited PCA | Pred Will prob RF Python sentiment | Presc Do GPS feedback frontier budding
Problem: gap; 6 steps + 4 effective; Collect Q-S-T-M via S-T-I-O-O-F-S (bias/pixels/privacy); Prep A-E-C-T + A/T/R (mask/pivot/dates/agg)
Hyp: H1/H0/Non/Dir/Stat; I reject true II keep false (teacher); 1-tail 1-dir 2-tail ≠; Na 250→274 t3.024>2.447 reject 7 steps
Model: Data/Uncontr/Decision → TC=F+VQ elasticity; objective→optimal; 5000 vs 3200-6800; Apple risk $1M>1k 1/5>1/100
Valid: independent; Conceptual/System/Data/Process; NS not NY; Eval Train/Valid/Test overfit vs k-fold leave-one-out; Class vs Reg
Interp: Gather→Research→Sort→Conclude→Recommend; Qual C-N-D + transcripts/calls/docs | Quant M-M-SD + Reg/Coh/Pred/Presc/Conj/Clus
Iterate: create-test-revise lean/Agile 7 pros 3 cons (creep/req/time)

U2: DW=central hetero→comprehensive DSS/ESS/MIS/BI; S/S/S → L(front)→W(index/agg)→Q(backend)→Tools R/Q/A/E/O; E-O-M (ODS real-time employees); Tools MarkLogic/Oracle/RedShift; Sectors A-B-H-P-T; 5 adv 5 disadv
Mart=dept subset single small; D DW→top big | I direct→DW bottom small | H both 1+2Path; Need6 Adv4 Dis2 Feat8 (Tableau/ETL)
KM: right→right→right; Explicit docs vs Tacit minds (Drucker learning org); IT Infra not outgrowth (Intranets/Lotus/Exchange); N-A-G-S-D-U-F (Assets competitors/tech; repo online); Sig Edge-Rel-Effic-Capital-Goodwill
Dec: S lower routine credit/MIS | Semi middle part Minneapolis/DSS | U senior novel Apple/ESS/GDSS; teams span
Simon 1960 I(MIS why/where)→D(DSS explore)→C(DSS/GDSS optimal)→I(MIS/project monitor) ↺ incentive fail→revisit
Systems: M routine | D models | E senior+FBCL/KPI profit | G group simultaneous; 60 paper 70 stand 80 custom →Web; trends data/rights/intranet/personal/extranet/team
BI: BA+mine+viz+tools+best → E(raw hetero)→C(warehouse cubes)→Q(ad-hoc dashboards/maps); hotel/bank/OLTP→BI pairs; Users A-I-H-B casual/power; Tools S-R-V-M-O; adv6 dis4 (cost/1.5yr); strategic/tactical/operational
OLAP: beach-ball July vs Sept; S-A-E-F; R SQL slow detail | M cube fast | H both +Specialized star; D down Y→M | R up NY→US | S 2D month | D sub | P rotate axes; Measure fact intersect
ARM: TID Bread/Milk...; S=XY/N C=Sxy/Sx L=C/Sy; 0.4/0.67/1.11>1 good not causality; layout/cross-sell
Analytic: F OVER(P-O-R); P group O order R window; SUM/COUNT/AVG/STD/MED/VAR + RANK/PRANK/DRANK/LEAD/LAG/FIRST/ROW; COUNT Mkt2 Sal3; RANK salary; SUM running 3k/8k/14k/21k/28.2k; Mkt12200 Sal15000
```

## Memory Aids – Mnemonics

- Lifecycle: **I-E-A-P-D-O** – *I Eat Apples, Predict, Decide, Optimize*. Process: **B-A-D-M-D** – *Business Analysts Do Model Deployment*.
- 4A: **What-Why-Will-Do** – *What happened? Why? What Will? What to Do?* Hook: **80-Limited-Prob-GPS**.
- DW types: **E-O-M** – *Enterprise-O-D-S-Mart*. Components: **L-W-Q-E** – *Load-Warehouse-Query-Enduser*.
- Mart: **D-I-H** – *Dependent-Direct-Hybrid (Top-Bottom-Both)*.
- KM: **N-A-G-S-D-U-F** – *Needs-Assets-Generation-Storage-Distribution-Utilization-Feedback*.
- Simon: **I-D-C-I** – *Intelligence-Design-Choice-Implementation*.
- Scorecard: **F-B-C-L** – *Financial-Business-Customer-Learning*.
- OLAP ops: **D-R-S-D-P** – *Drill-Roll-Slice-Dice-Pivot (Down-Up-2D-Sub-Rotate)*. Arch: **S-A-E-F**.
- ARM: **S-C-L** – *Support-Confidence-Lift (0.4-0.67-1.11)*. OVER: **P-O-R** – *Partition-Order-Range*.
- History: **60-70-80** – *MIS paper, DSS standalone, ESS custom*.

## Source Traceability & Quality Control

- **Source: UNIT I NOTES.pdf** – All U1-Q1→Q7 definitions, steps, 8 charts, 7 methods, sodium/t-test numbers, TC=F+VQ, 5000/3200-6800, Apple, NS/NY, Hold-Out/k-fold, Qual/Quant lists, Agile pros/cons.
- **Source: UNIT II NOTES.pdf** – All U2-Q8→Q16 definitions, DW/Mart/KM/Decision/Simon/MIS-BI/OLAP/ARM/Analytic tables, numbers, examples (credit/Minneapolis/Apple-MS-Sony, incentive, hotel/bank, beach-ball, TID, salary tables).
- **Source: Conversation context** – Priority 15-mark list Q1-Q16 structure, syllabus topic names, visualization/decision lists.
- **Additional explanation: General academic context** – Labelled inline (e.g. DW TB/GB sizes, math-analytic enrichment, advantages phrasing). No unsupported topic presented as PDF; limited-detail topics marked with NOTE quote.
- Checklist: [x] Both PDFs fully reviewed incl. diagrams/tables/images. [x] U1+U2 covered. [x] 16×15M in 14-part format. [x] Definitions/comparisons/workflows/diagrams/adv/applications/2-5-viva/case/LMR/mnemonics. [x] Terminology preserved. [x] Obsidian markdown (H1-H3, bullets, tables, blockquotes, code ASCII, separators, TOC links). [x] Exam-drawable simple diagrams.

---

*End of BUSINESS_ANALYTICS_SEMESTER_MASTER_NOTES.md – Study directly, draw every diagram once, memorize bold numbers, write one 15-mark answer per day before exam.*
