# 📊 Landing Page A/B Test Analysis

## 🧠 Project Overview

This project analyses an A/B test conducted to evaluate whether a new landing page (`/lander-1`) performs better than the original homepage (`/home`) in terms of reducing bounce rate.

The goal is to determine whether the observed difference in bounce rates is statistically significant and can support a business decision.

---

## 🎯 Objective

- Compare bounce rates between two landing pages
- Determine if the new page leads to improved user engagement
- Validate results using statistical methods

---

## 📂 Dataset

The analysis uses two datasets:

- **website_sessions**  
  Contains session-level data including traffic source and campaign

- **website_pageviews**  
  Contains page-level interactions for each session

---

## ⚙️ Methodology

### 1. Data Filtering
- Selected sessions before **July 28, 2012**
- Filtered for:
  - `utm_source = 'gsearch'`
  - `utm_campaign = 'nonbrand'`

### 2. A/B Test Window
- Identified the first occurrence of `/lander-1`
- Excluded all pageviews before this point to ensure fair comparison

### 3. Data Preparation
- Joined session and pageview data
- Identified landing page per session
- Counted pageviews per session

### 4. Bounce Rate Calculation
- Bounce defined as sessions with only **1 pageview**
- Calculated:
  - Total sessions
  - Bounced sessions
  - Bounce rate per landing page

---

## 📈 Results

| Landing Page | Sessions | Bounce Rate |
|-------------|---------|------------|
| /home       | 2261    | 0.58       |
| /lander-1   | 2316    | 0.53       |

👉 The new landing page shows a **5% reduction in bounce rate**

---

## 📊 Statistical Analysis

To determine if the improvement is statistically significant:

- Used **confidence interval approach (95%)**
- Calculated:
  - Point estimate (difference in bounce rates)
  - Standard error
  - Margin of error
  - Confidence interval

### Interpretation:
- If the confidence interval **does not include 0**, the result is statistically significant

---

## ✅ Conclusion

- The new landing page (`/lander-1`) has a lower bounce rate than the original page
- Statistical testing confirms whether this difference is significant at the 95% confidence level

---

## 🛠️ Tools & Technologies

- **Databricks (SQL)** → data processing & transformation  
- **Python (pandas, math)** → statistical analysis   

---

## 📌 Key Learnings

- How to structure and analyse an A/B test
- Importance of filtering data correctly before analysis
- Understanding variance, standard error, and confidence intervals
- Translating statistical results into business decisions

---

## 🚀 Future Improvements

- Perform hypothesis testing using p-values
- Segment analysis (device type, new vs returning users)
- Extend to multi-variant testing
- Automate the process for repeated experiments

---

## 📎 Notes

This project follows a guided case study from Maven Analytics and has been independently implemented and validated.

---
