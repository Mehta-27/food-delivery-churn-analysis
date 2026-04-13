# EDA Viva Guide — Food Delivery Customer Churn Project

> **How to use this file:** Read each section before your viva. Every block maps
> directly to a step in `eda_1.ipynb`. Questions your examiner is likely to ask
> are marked **Q:** and model answers follow immediately.

---

## Quick-Reference Card

| Item | Value |
|------|-------|
| Dataset | `onlinedeliverydata.csv` |
| Total records | **388 rows** |
| Total features | **55 columns** |
| Target variable | `Output` (Yes = retained, No = churned) |
| Churn rate | **22.4%** (87 out of 388) |
| Missing values | **1** (in `Reviews` column only) |
| Duplicate rows | **102** (same respondent, different entries — not removed as data is survey-based) |
| Scale used for ratings | **5-point Likert scale** (1 = Strongly Disagree → 5 = Strongly Agree) |

---

## Step 1 — Setup & Data Loading

### What was done
Imported the required Python libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`) and loaded the CSV dataset into a DataFrame. A consistent colour palette was defined to make all plots visually uniform.

### Why these libraries?
| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning, grouping, aggregation |
| `numpy` | Numerical operations, array handling |
| `matplotlib` | Low-level plot creation, figure layout |
| `seaborn` | High-level statistical plots, built on matplotlib |

### Likely Viva Questions

**Q: Why do we set `warnings.filterwarnings('ignore')`?**  
To suppress non-critical deprecation warnings during execution so the notebook output stays clean and readable.

**Q: What does `sns.set_theme(style='whitegrid')` do?**  
It sets a global white background with faint grid lines on all plots, which improves readability compared to the default matplotlib style.

**Q: Why define a colour palette at the top?**  
Consistency. Using the same green for "retained" and orange/red for "churned" across every chart trains the reader's eye — they don't have to re-interpret colours on every plot.

---

## Step 2 — Data Overview

### What was done
Loaded the dataset and organised all 55 columns into 9 logical groups to make the scope of the data clear before any analysis.

### Column Groups

| Group | # Columns | Description |
|-------|-----------|-------------|
| Demographics | 7 | Who the customer is |
| Location | 3 | Where they are (lat, long, pin code) |
| Ordering Behavior | 9 | How and when they order |
| Reasons TO Order | 7 | Motivations for using online delivery |
| Reasons NOT to Order | 7 | Barriers / deterrents |
| Delivery Issues | 12 | Problems with delivery process |
| Food & Service | 8 | Quality of food and service staff |
| Target | 1 | `Output` — churn or retain |
| Free Text | 1 | `Reviews` — open-ended responses |

### Column Type Breakdown
- **Numerical columns:** 5 (`Age`, `Family size`, `latitude`, `longitude`, `Pin code`)
- **Categorical columns:** 50 (including all Likert-scale ratings stored as text)

### Likely Viva Questions

**Q: Why are rating columns categorical and not numerical?**  
They were collected as text labels ("Agree", "Disagree", etc.) in the original survey. Before any mathematical analysis, they must be encoded to numbers (1–5).

**Q: What is the purpose of the data overview step?**  
To understand the structure before touching the data — how many rows, what types of columns exist, and which columns belong to which topic. This prevents wrong assumptions and guides the cleaning and analysis plan.

**Q: Why was the `Reviews` column not used in the analysis?**  
It is free-text (open-ended), requiring Natural Language Processing (NLP/sentiment analysis) to extract value. Since the project focuses on structured survey data, this column was left aside.

---

## Step 3 — Data Quality Check

### What was done
Three quality checks were performed:
1. **Missing value audit** — counted nulls in each column
2. **Duplicate row check** — identified identical rows
3. **Likert encoding** — converted 5-text-level ratings to integers 1–5
4. **Target encoding** — created a binary `Churn` column

### Findings

| Quality Check | Result | Action Taken |
|--------------|--------|--------------|
| Missing values | 1 (in `Reviews`) | Ignored — negligible, < 0.3% |
| Duplicate rows | 102 rows appear more than once | Retained — survey data where same person may rate differently across forms |
| Likert scale | All 34 rating columns use consistent 5 labels | Mapped to 1–5 numbers |
| Target variable | `Yes` = 301, `No` = 87 | Created `Churn` = 1 if Output == 'No' |

### Encoding Applied
```
Strongly disagree → 1
Disagree          → 2
Neutral           → 3
Agree             → 4
Strongly agree    → 5
```

### Likely Viva Questions

**Q: What is a missing value and how did you handle it?**  
A missing value is a cell with no data (shown as `NaN` in pandas). In our dataset, only 1 value was missing — in the `Reviews` column. Since it's just 1 out of 388 rows and in a free-text column we don't use for modelling, we ignored it.

**Q: Should you remove duplicate rows?**  
It depends on the context. In transactional data, duplicates are errors. In survey data, duplicate-looking rows could mean different people gave the same answers. We kept them since removing 102 rows (26% of data) would significantly reduce the sample size without clear justification.

**Q: Why encode Likert ratings to numbers?**  
Machine learning models and statistical functions (mean, correlation) require numerical inputs. Text labels like "Agree" cannot be averaged or subtracted — numbers can.

**Q: Why is `Output = No` treated as Churn = 1?**  
In business terms, a customer who answers "No" to continuing to use the service has churned. We encode churn as 1 (positive class) and retention as 0 so that standard binary classification models predict the churn probability correctly.

---

## Step 4 — Who Are Our Customers? (Demographics)

### What was done
Analysed the distribution of customers across gender, age, occupation, income, education, and marital status using bar charts, histograms, and pie charts.

### Key Numbers

| Demographic | Finding |
|-------------|---------|
| **Age range** | 18 – 33 years (mean = **24.6 years**) |
| **Gender** | Male: 222 (57.2%) / Female: 166 (42.8%) |
| **Occupation** | Student: 207 (53.4%) — largest group |
| **Monthly Income** | No Income: 187 (48.2%) — majority |
| **Education** | Graduate: 177 / Post Graduate: 174 — nearly equal |
| **Marital Status** | Single: 268 (69.1%) |
| **Family Size** | Mode = 3 members |

### What this tells us
The typical respondent is a **young, single, male student with no income** — representing the exact demographic that heavily uses food delivery apps in urban India. This validates the dataset's relevance for a food delivery churn study.

### Likely Viva Questions

**Q: What is demographic analysis in EDA?**  
It is the process of studying the characteristics of the population in the dataset — who the people are in terms of age, gender, income, education etc. It helps us understand if our data is representative and whether different groups behave differently.

**Q: Why is age distribution important for a food delivery company?**  
Age affects ordering habits. Younger customers are more tech-savvy, more likely to use apps, and more price-sensitive (due to lower income). Understanding the age distribution helps the company target promotions and design user experiences appropriately.

**Q: What does a histogram show vs a bar chart?**  
- **Histogram:** Used for continuous numerical variables (like Age). Shows frequency distribution across value ranges (bins).
- **Bar chart:** Used for categorical variables (like Gender, Occupation). Each bar represents a distinct category.

**Q: Why do most respondents have "No Income"?**  
Because 53.4% of respondents are students, who typically don't have a regular income. This is consistent with the 18–26 age range that dominates the dataset.

**Q: What insight does Family Size give us?**  
A family size of 3 (mode) suggests respondents are young adults possibly living with family or in small households. Smaller households tend to order food more frequently since cooking for fewer people has higher per-person cost and effort.

---

## Step 5 — How Do They Order? (Ordering Behavior)

### What was done
Analysed how customers interact with the food delivery service — the channel they use, what food they order, their preferences, and when they order.

### Key Numbers

| Behavior | Top Category | Count / % |
|----------|-------------|-----------|
| **Ordering Channel** | Food delivery apps | 358 / 92.3% |
| **Meal Type** | Snacks | 124 (32%), Lunch 120 (30.9%) |
| **Food Preference** | Non-Veg (Lunch/Dinner) | 315 / 81.2% |
| **Order Timing** | Anytime (Mon–Sun) | 269 / 69.3% |
| **Time influences order** | Yes | 301 / 77.6% |

### What this tells us
An overwhelming **92.3%** use food delivery apps (like Swiggy/Zomato). Snacks and lunch dominate meal choices. The majority order **anytime** rather than limiting to weekdays or weekends, and **77.6% say time of day influences their decision** to order.

### Likely Viva Questions

**Q: What does ordering behavior analysis tell a food delivery business?**  
It reveals which channels to invest in, what menu items to promote, when to run offers, and how to schedule delivery staff. For example, if 92% use apps, the company should prioritise app UX and push notifications over call centres.

**Q: What chart type was used for ordering behavior and why?**  
Pie charts were used for channel, meal type, and food preference because these are parts of a whole (they show proportional share). Bar charts were used for order timing because the categories are sequential and comparisons of exact counts matter.

**Q: Why is "Influence of time" important for churn prediction?**  
If a customer's ordering decision is highly time-driven (e.g., only orders at specific times), disruptions at those times (late delivery, unavailable slots) have higher churn impact. Understanding this allows targeted intervention.

---

## Step 6 — Why They Do (or Don't) Order Online

### What was done
Computed the mean Likert score (1–5) for each motivation/barrier factor and plotted them as horizontal bar charts — green for reasons TO order, orange/red for barriers.

### Reasons TO Order Online (Mean Scores)

| Factor | Mean Score | Interpretation |
|--------|-----------|----------------|
| Good Tracking system | **3.81** | Highest motivator |
| More restaurant choices | **3.78** | Strong positive pull |
| Ease and convenient | **3.76** | Core value proposition |
| Time saving | **3.74** | Key benefit for busy users |
| Easy Payment option | **3.59** | Digital payment comfort |
| More Offers and Discount | **3.54** | Price sensitivity |
| Good Food quality | **3.49** | Lowest — quality concern |

> All scores > 3.0 means customers *agree* with all these reasons on average.

### Barriers to Ordering Online (Mean Scores)

| Factor | Mean Score | Interpretation |
|--------|-----------|----------------|
| Health Concern | **3.28** | Biggest barrier — hygiene worry |
| Late Delivery | **3.22** | Second biggest — operational issue |
| Poor Hygiene | **3.13** | Related to health concern |
| Self Cooking | **3.09** | Lifestyle / preference conflict |
| Bad past experience | **2.89** | Below neutral — not a major concern |
| Unavailability | **2.76** | Service gap |
| Unaffordable | **2.49** | Price not a major deterrent |

> Scores > 3.0 mean the barrier is actively relevant.

### Likely Viva Questions

**Q: What is a Likert scale and why is it used in surveys?**  
A Likert scale is an ordinal rating scale — typically 5 or 7 levels — used to measure attitudes or opinions. It captures *degree of agreement*, not just yes/no, giving richer data. Our dataset uses a 5-point scale: Strongly Disagree (1) to Strongly Agree (5).

**Q: What does a mean score above 3.0 on a Likert scale mean?**  
3.0 is the neutral midpoint. A mean above 3.0 means respondents generally *agree* with the statement. A mean below 3.0 means they generally *disagree*.

**Q: Why is "Good Food quality" the weakest reason to order?**  
With a mean of 3.49, customers still agree with it, but it scores lowest among motivations. This suggests that while food quality matters, customers primarily order online for *convenience*, *variety*, and *tracking* — not necessarily because they expect better quality than home-cooked food.

**Q: What is the most actionable finding from this step?**  
**Late Delivery (3.22) and Health Concern (3.28) are the top two barriers** — both are operational issues the company can directly address. Improving delivery speed and packaging hygiene would reduce the top two deterrents.

**Q: What is the difference between a motivation and a barrier in survey analysis?**  
A motivation is a positive factor that *increases* the likelihood of using the service. A barrier is a negative factor that *decreases* it. Plotting both together helps identify what to strengthen and what to fix.

---

## Step 7 — Churn Analysis

### What was done
The core analytical step. Examined:
1. Overall churn distribution (class balance)
2. Churn rate by occupation, income, age group, gender
3. Which features show the biggest gap between retained and churned customers
4. Feature correlation with churn (Pearson r)

### 7a. Class Balance

| Class | Count | Percentage |
|-------|-------|------------|
| Retained (Yes) | **301** | **77.6%** |
| Churned (No) | **87** | **22.4%** |
| **Total** | **388** | **100%** |

**Class imbalance ratio ≈ 3.5 : 1** (retained : churned)

### 7b. Churn Rate by Demographics

**By Occupation:**

| Occupation | Churn Rate |
|-----------|------------|
| Self Employed | **37.0%** ← highest |
| Employee | **35.6%** |
| House Wife | **22.2%** |
| Student | **11.1%** ← lowest |

**By Monthly Income:**

| Income Bracket | Churn Rate |
|---------------|------------|
| No Income | **12.3%** ← lowest |
| Below Rs.10,000 | 24.0% |
| 10,001 – 25,000 | 28.9% |
| **25,001 – 50,000** | **39.1%** ← highest |
| More than 50,000 | 29.0% |

**By Gender:**

| Gender | Churn Rate |
|--------|------------|
| Female | 24.1% |
| Male | 21.2% |

**By Age Group:**

| Age Group | Churn Rate |
|-----------|------------|
| 18–20 | 14.3% |
| 21–23 | **9.8%** ← lowest |
| 24–26 | 25.5% |
| **27–29** | **50.0%** ← highest |
| 30+ | 29.4% |

### 7c. Top 8 Features — Retained vs Churned (Mean Scores)

| Feature | Retained | Churned | Gap |
|---------|----------|---------|-----|
| Time saving | **4.08** | 2.57 | **1.51** |
| Ease and convenient | **4.08** | 2.66 | 1.42 |
| More restaurant choices | **4.07** | 2.77 | 1.30 |
| Easy Payment option | **3.90** | 2.51 | 1.39 |
| More Offers and Discount | **3.86** | 2.44 | 1.42 |
| Late Delivery | 3.03 | **3.89** | 0.86 |
| Unaffordable | 2.29 | **3.17** | 0.88 |
| Good Food quality | **3.67** | 2.87 | 0.80 |

### 7d. Top 12 Feature Correlations with Churn (Pearson r)

| Feature | r | Meaning |
|---------|---|---------|
| Ease and convenient | **−0.609** | Strong: high convenience = low churn |
| Time saving | **−0.560** | Strong: time benefit = low churn |
| More Offers and Discount | −0.501 | Moderate negative |
| More restaurant choices | −0.501 | Moderate negative |
| Easy Payment option | −0.500 | Moderate negative |
| Late Delivery | **+0.324** | Positive: delays drive churn |
| Good Food quality | −0.314 | Moderate negative |
| Unaffordable | **+0.307** | Positive: cost concern drives churn |
| Good Tracking system | −0.302 | Moderate negative |
| Self Cooking | +0.246 | Positive: home cooking preference = churn |
| Health Concern | +0.203 | Positive |
| Bad past experience | +0.191 | Positive |

### Likely Viva Questions

**Q: What is customer churn?**  
Churn refers to customers who stop using a product or service. In our dataset, customers who answered "No" to continuing online food delivery are considered churned. A churn rate of 22.4% means about 1 in 5 customers left.

**Q: What is class imbalance and why does it matter?**  
Class imbalance occurs when the target variable is not evenly distributed — 77.6% retained vs 22.4% churned (3.5:1 ratio). This matters because a naive model can achieve 77.6% accuracy by predicting "retained" for everyone, without learning to detect actual churn. Fix: apply **SMOTE** (Synthetic Minority Over-sampling Technique) before modelling.

**Q: Why do students have the lowest churn rate (11.1%)?**  
Students rely heavily on food delivery — they often lack time and cooking facilities. They also benefit most from student discounts and free delivery offers, making the service attractive and sticky.

**Q: Why do ₹25,001–50,000 income customers churn the most (39.1%)?**  
This group has disposable income and therefore higher expectations. They are more likely to switch if quality or speed doesn't meet their standards. They can also afford restaurant dining as an alternative.

**Q: Why do 27–29 year olds have the highest churn rate (50%)?**  
This age group is transitioning into full employment or marriage — they may cook more at home, eat out with partners, or have busier schedules reducing tolerance for late deliveries.

**Q: What does Pearson correlation tell us here?**  
Pearson r measures linear relationship between a feature and churn.
- **r = −0.609** for "Ease and convenient": as convenience score rises, churn drops strongly.
- **r = +0.324** for "Late Delivery": as delivery delay concern rises, churn rises.
- Values range from −1 (perfect negative) to +1 (perfect positive).

**Q: What is the difference between correlation and causation?**  
Correlation shows two variables move together; it does not prove one causes the other. "Ease and convenient" correlating with lower churn doesn't mean making the app more convenient *will cause* retention — other variables may be involved. EDA uses correlation to *identify candidates* for modelling, not to draw causal conclusions.

**Q: Which two features are the strongest predictors of churn based on your EDA?**  
**"Ease and convenient" (r = −0.609)** and **"Time saving" (r = −0.560)**. Customers who strongly value these are very unlikely to churn. These should be top priority features in the classification model.

**Q: What does the grouped bar chart in Step 7 show?**  
It shows the 8 features with the largest score gap between retained (green) and churned (orange) customers. A large gap — like "Time saving" (4.08 vs 2.57) — means the feature strongly discriminates between the two groups.

---

## Step 8 — Key Findings Summary

### Final Summary Table

| Metric | Value |
|--------|-------|
| Total respondents | 388 |
| Features analysed | 55 columns |
| Missing values | 1 (negligible) |
| Retained customers | 301 (77.6%) |
| Churned customers | 87 (22.4%) |
| Age range | 18–33 (mean 24.6) |
| Dominant occupation | Student (53.4%) |
| Top reason to order | Good Tracking system (3.81) |
| Top barrier | Health Concern (3.28) |
| Strongest churn predictor | Ease & convenient (r = −0.609) |
| Highest churn segment | Income ₹25,001–50,000 (39.1%) |

### Likely Viva Questions

**Q: Summarise your EDA in 3 sentences.**  
> The dataset contains 388 survey responses from young urban food delivery customers, mostly students aged 18–33. The overall churn rate is 22.4%, with higher-income customers, employees, and 27–29 year olds showing the highest churn risk. Customers who value convenience, time saving, and offers are the least likely to churn, while complaints about late delivery and health concerns are the biggest push factors.

**Q: What is the most surprising finding?**  
**Students (the poorest group) churn the least (11.1%)** while **middle-income earners churn the most (39.1%)**. This is counter-intuitive — you'd expect price-sensitive customers to churn more — but it shows loyalty is driven more by dependency and habit than by income level.

**Q: What would you improve in the EDA?**  
1. Sentiment analysis on the `Reviews` column for qualitative churn signals.
2. Chi-square tests to formally check if categorical features are statistically associated with churn.
3. Interaction features (e.g., Income × Late Delivery concern) to capture combined effects.
4. Full correlation heatmap to identify multicollinearity before modelling.

**Q: What is the next step after EDA?**  
Feature Engineering and Model Building (`model_2.ipynb`):
1. Encode categorical features (ordinal/one-hot encoding)
2. Apply **SMOTE** to balance the 3.5:1 class imbalance
3. Train: Logistic Regression (baseline), Random Forest, XGBoost
4. Evaluate using **F1-score and ROC-AUC** (not just accuracy)

---

## General EDA Theory Questions

**Q: What is EDA?**  
EDA is the process of using statistical summaries and visualisations to understand a dataset *before* building models. It helps identify patterns, spot anomalies, test assumptions, and check data quality. Popularised by John Tukey in 1977.

**Q: What are the main steps of EDA?**  
1. Data loading & overview (shape, dtypes, sample rows)
2. Data quality (missing values, duplicates, outliers)
3. Univariate analysis (each variable individually)
4. Bivariate analysis (two variables together)
5. Multivariate analysis (correlation matrix, grouped comparisons)
6. Insight summarisation

**Q: What is univariate vs bivariate vs multivariate analysis?**  
- **Univariate:** One variable — e.g., age distribution histogram.
- **Bivariate:** Two variables — e.g., churn rate by occupation.
- **Multivariate:** Three or more — e.g., correlation matrix of all features.

**Q: When would you use a bar chart vs histogram vs pie chart?**  
- **Bar chart:** Comparing counts across discrete categories.
- **Histogram:** Distribution of a continuous variable.
- **Pie chart:** Proportional composition of a whole (≤5 categories ideal).

**Q: What is the importance of EDA in a BI/data mining project?**  
EDA ensures you understand your data before building models. Without it:
- You'd train on dirty data (wrong types, missing values)
- You'd miss patterns that should inform feature selection
- You couldn't explain *why* a model predicts what it does
- You'd have no baseline to compare model results against

In a BI context, EDA itself delivers business insights (like identifying high-churn segments) without needing a model at all.

---

*Prepared for the viva of Food Delivery Customer Churn — Data Mining & Business Intelligence Mini Project.*  
*Dataset: `onlinedeliverydata.csv` | EDA Notebook: `eda_1.ipynb`*
