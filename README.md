# 📊 Global Services & Branch Revenue Analysis (2023)

An end-to-end Exploratory Data Analysis (EDA) and Executive KPI Dashboard evaluating **48,000 service transactions** ($195.32M total revenue) across **4 global branches** and **5 consulting departments** in 2023.

---

## 📌 Project Overview & Business Questions
This project investigates operational performance, pricing tier leverage, client concentration, and data integrity to provide actionable recommendations for executive leadership. Specifically, it answers five core business questions:
1. **Data Quality Audit:** Are there missing values, duplicate IDs, revenue calculation errors, or operational anomalies?
2. **Regional Performance:** Which countries and regions drive overall revenue, billable volume, and average hourly rates?
3. **Service & Department Mix:** How is revenue distributed across departments, service types, and hourly rate tiers?
4. **Seasonality & High-Value Deals:** What do monthly revenue trends and daily run-rates look like, and what share comes from high-value deals (`>= $5,000`)?
5. **Client Concentration & Action Plan:** Who are the top revenue-generating clients, and what strategic actions should leadership prioritize?

---

## 🔍 Key Insights & Findings

### 1. Executive Headline KPIs
* **Total Revenue:** `$195,319,800` across `48,000` completed engagements (`216,782` total billable hours).
* **Deal Economics:** Average deal size of `$4,069.16` at a blended average hourly rate of `$902.07`[cite: 1].
* **High-Value Deal Leverage:** Deals `>= $5,000` represent only **30.2%** of order volume (`14,501` deals) but generate **58.9%** of total revenue (`$114.97M`)[cite: 1].

### 2. Regional & Branch Performance
* **United Kingdom (Europe - `EM`):** Top revenue driver generating **$73.69M (37.73%)** across 17,981 services[cite: 1].
* **United States (Americas - `AM`) & China (APAC - `AP`):** Nearly tied in second place, contributing **$48.77M (24.97%)** and **$48.76M (24.96%)** respectively[cite: 1].
* **Nigeria (EMEA - `EA`):** Contributes **$24.10M (12.34%)** with the lowest average hourly rate (`$891.04/hr`)[cite: 1].

### 3. Department & Pricing Tier Mix
* **Balanced Department Distribution:** Revenue is evenly split (~20% each) across all five departments: **Audit** (`$39.22M`), **Management** (`$39.22M`), **Advisory** (`$39.02M`), **Tax** (`$38.99M`), and **Legal** (`$38.86M`)[cite: 1].
* **Rate Tier Impact:** While service volume is evenly distributed across the 5 pricing tiers (`$300` to `$1,500/hr`), the top tier (`$1,500/hr`) generates **33.33% (`$65.09M`)** of total revenue—over 5x the revenue of the `$300/hr` tier (`6.60%`)[cite: 1].

### 4. Data Quality & Operational Anomalies
* **Clean Core Schema:** `0` missing values, `0` duplicate `service_id`s, `0` unmatched branch codes, and `0` arithmetic mismatches (`hours * hourly_rate == total_revenue`)[cite: 1].
* **Date Coverage Gap:** Covers 364 days (`2023-01-01` to `2023-12-30`); records for **`2023-12-31`** are missing from the extract[cite: 1].
* **String Formatting & Truncation:** Trimmed trailing whitespace on `2,787` client records and flagged `1,659` unique client names hitting a 20-character source truncation cap (e.g., `"Ramirez, Rodriguez a"`)[cite: 1].
* **Extended-Hour Outliers:** Identified `37` engagements exceeding the standard 8-hour cap (ranging from `9` to `29` hours), isolated exclusively within **Audit** (24) and **Tax** (13) for early records (`service_id <= 445`)[cite: 1].

---

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`[cite: 1]

---

## 📂 Repository Structure
```text
├── data/
│   ├── Services_data.csv        # Raw transactional dataset (48,000 rows, 11 columns)
│   └── Branch_data.csv          # Branch lookup table (4 branches, 3 columns)
├── Global_Services_Revenue_Analysis.ipynb   # Main Jupyter Notebook with cleaning, EDA & dashboard
└── README.md                    # Project documentation and key findings
```[cite: 1]

---

## 🚀 How to Run Locally
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR-USERNAME/global-services-revenue-analysis.git](https://github.com/YOUR-USERNAME/global-services-revenue-analysis.git)
   cd global-services-revenue-analysis
