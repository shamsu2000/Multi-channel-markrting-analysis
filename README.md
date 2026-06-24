# Multi-channel-markrting-analysis

An end-to-end data science project utilizing **Python**, **pandas**, and **statsmodels** to build an Ordinary Least Squares (OLS) Multiple Linear Regression model. This project analyzes a marketing dataset to detect multicollinearity, validate regression assumptions, and optimize advertising spend across multiple channels to maximize sales revenue.

---

## 📊 Project Overview
In this project, we analyze how different marketing channels (**TV, Radio, Social Media, and Influencer Tiers**) impact **Sales**. By employing statistical techniques, we transition from an unoptimized multi-channel approach to a streamlined, data-driven strategy that isolates which channels truly drive growth and which ones act as financial dead weight.

### Core Objectives:
* Run exploratory data analysis (EDA) and visualize distribution patterns.
* Handle categorical encoding for multi-level variables (`TV` and `Influencer`) while avoiding the dummy variable trap.
* Screen for multicollinearity using **Variance Inflation Factor (VIF)**.
* Fit, evaluate, and iteratively refine an OLS regression model.
* Perform residual diagnostics to validate model assumptions (Linearity, Homoscedasticity, and Normality).
* Synthesize findings into actionable executive budget recommendations.

---

## 🗂️ Dataset Architecture
The dataset consists of **572 rows** of campaign records with the following attributes:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `TV` | Categorical | Budget tier allocated to television (`Low`, `Medium`, `High`) |
| `Radio` | Continuous | Capital expenditure on radio advertising |
| `Social Media` | Continuous | Capital expenditure on social media platforms |
| `Influencer` | Categorical | Tier of the primary campaign influencer (`Macro`, `Mega`, `Micro`, `Nano`) |
| `Sales` | Continuous | Total revenue generated (Target Variable) |

---

## 📈 Methodology & Pipeline

### 1. Data Preprocessing & Dummy Coding
Categorical columns are converted into numeric values using one-hot encoding (`pd.get_dummies`), dropping the first category to establish a baseline group for comparison:
* **TV Baseline:** `High`
* **Influencer Baseline:** `Macro`

### 2. Multicollinearity Assessment
We calculated the Variance Inflation Factor (VIF) to ensure independent variables weren't over-correlated. All features returned a **VIF < 5.0**, indicating that the data was safe for linear modeling.

### 3. Model Optimization (Feature Selection)
The initial full model was refined by removing statistically insignificant features ($p > 0.05$). 
* Both `Social Media` ($p = 0.837$) and all `Influencer` tiers ($p > 0.38$) were dropped.
* **Result:** The optimized, parsimonious model achieved an **Adjusted $R^2$ of 0.904**, successfully capturing **90.4%** of the total variance in sales using only `Radio` and `TV` features.

---

## 📝 Key Insights & Model Coefficients

The finalized regression equation is defined as:

$$\text{Sales} = 218.53 + 2.97(\text{Radio}) - 154.30(\text{TV\_Low}) - 75.31(\text{TV\_Medium})$$

### Interpretation Breakdown:
* **Radio Spend:** For every additional unit spent on Radio advertising, Sales increase by **2.97 units**, holding all other variables constant.
* **TV Low Tier:** Scaling down from a **High TV budget** to a **Low TV budget** reduces sales by an average of **154.30 units**.
* **TV Medium Tier:** Scaling down from a **High TV budget** to a **Medium TV budget** reduces sales by an average of **75.31 units**.

---

## 🚀 Business Recommendations
1. **Maximize Investment in TV Campaigns:** TV spend is the primary anchor of total sales revenue. Maintain maximum funding at the "High" tier across core campaigns.
2. **Aggressively Scale Radio Spend:** Radio shows a powerful, predictable, and statistically significant positive return on investment.
3. **Defund Social Media and Influencer Marketing:** The data proves these initiatives do not drive meaningful sales variations. Freeze direct spending here and reallocate capital into the TV and Radio streams.
