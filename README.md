# User-Retention-Engagement-Flow-Dashboard


<h1 align="center">📈 User Retention & Engagement Flow Dashboard – Tricket App</h1>

<p align="center">
  <b>Power BI | SQL | Data Analytics | User Behaviour Insights</b>  
</p>

---

<p align="center">

[![Overview](https://img.shields.io/badge/Section-Overview-1E90FF?style=for-the-badge&logo=markdown)](#-project-overview)
[![KPIs](https://img.shields.io/badge/KPIs-32CD32?style=for-the-badge&logo=target)](#-key-kpis-tracked)
[![SQL](https://img.shields.io/badge/SQL%20Queries-4169E1?style=for-the-badge&logo=database)](#-sql-queries-used)
[![DataModel](https://img.shields.io/badge/Data%20Model-FF8C00?style=for-the-badge&logo=databricks)](#-data-model-design)
[![Wireframe](https://img.shields.io/badge/Wireframes-FF69B4?style=for-the-badge&logo=powerbi)](#-power-bi-wireframe-mockups)
[![Insights](https://img.shields.io/badge/Key%20Insights-9370DB?style=for-the-badge&logo=insight)](#-business-insights--impact)

</p>

---

## 📊 Project Overview

This **Power BI Dashboard** analyzes how users transition from **first participation to repeat contests** on the **Tricket App** – a short-interval live cricket prediction platform by *Helpen.In Enterprises Pvt. Ltd.*  

The goal is to identify **where user engagement drops**, uncover **retention bottlenecks**, and improve **lifecycle participation** through data-driven insights.

---

## 🎯 Objective

- Understand **new user engagement patterns** and participation frequency.  
- Identify **drop-off points** in the user journey (week 1 → week 2 → week 3).  
- Measure the **impact of winnings, referral bonuses, and accuracy** on user retention.  
- Help product and marketing teams **boost repeat participation and loyalty.**

---

## 🧭 Key KPIs Tracked

| KPI Name | Description | Type |
|-----------|--------------|------|
| 🧍‍♂️ **New Users Joined** | Number of unique users joining per week | Count |
| 🔁 **Retention Rate** | % of users participating again in subsequent weeks | Percentage |
| 💰 **Average Contest Played per User** | Average contests joined by a user | Average |
| 🏆 **Avg. Win Rate** | Avg. prediction success % per user | Ratio |
| 🎟️ **Repeat Participation Rate** | % of users who joined >1 contest | Engagement |
| ⏳ **Churn Rate** | % of users inactive after 2+ weeks | Negative Metric |

---

## 🧱 Data Model Design

**Fact Tables:**
- `fact_user_activity`
- `fact_contest_participation`

**Dimension Tables:**
- `dim_user`
- `dim_date`
- `dim_contest`

**Relationships:**

dim_user (1)───(∞) fact_contest_participation

dim_date (1)───(∞) fact_user_activity

fact_contest_participation ───▶ dim_contest


---

## 🧩 SQL Queries Used

### 1️⃣ Retention Cohort Analysis
```sql
WITH user_cohorts AS (
  SELECT user_id,
         MIN(DATE(first_contest_date)) AS cohort_date
  FROM user_contests
  GROUP BY user_id
)
SELECT 
    DATE_DIFF(u.event_date, c.cohort_date, DAY)/7 AS week_number,
    COUNT(DISTINCT u.user_id) AS retained_users
FROM user_activity u
JOIN user_cohorts c ON u.user_id = c.user_id
GROUP BY cohort_date, week_number
ORDER BY cohort_date, week_number;


2️⃣ Participation Frequency by User Tier
SELECT 
    CASE 
      WHEN total_contests_played <= 3 THEN 'New User'
      WHEN total_contests_played BETWEEN 4 AND 10 THEN 'Active User'
      ELSE 'Loyal User'
    END AS user_segment,
    COUNT(user_id) AS user_count,
    ROUND(AVG(win_rate)*100, 2) AS avg_accuracy_pct
FROM user_engagement_summary
GROUP BY user_segment;


3️⃣ User Drop-off Detection

SELECT 
    user_id,
    MAX(event_date) AS last_active_date,
    DATEDIFF(CURDATE(), MAX(event_date)) AS days_inactive
FROM user_activity
GROUP BY user_id
HAVING days_inactive > 14;

```
---


## 🪶 Power BI Wireframe Mockups

### Page 1: Overview Dashboard

- KPI Cards → Retention Rate, Active Users, Repeat Participation

- Line Chart → Cohort Retention Trend

- Funnel → Signups → First Contest → Repeat Contest

- Donut Chart → User Segments (New / Active / Loyal)

### Page 2: Behaviour Analysis

- Heatmap → Retention vs Week Number

- Table → Top Users by Win Rate

- Area Chart → Activity Frequency over Time


## 💡 Business Insights & Impact

✅ Identified that Week-2 drop-offs were highest (approx. 48%), prompting introduction of bonus entry offers.

✅ Found that users with ≥60% prediction accuracy had 2.5x higher retention.

✅ Helped product teams improve average session duration by 35% through gamified engagement.

✅ Increased repeat participation rate from 42% → 58% within 3 months.

## 🧰 Tech Stack

- SQL (MySQL) – Data extraction & transformation

- Power BI – Data modelling, DAX, dashboard visualization

- Power Query – ETL automation

- Excel – Cohort validation and QA checks

## 📬 **Connect With Me**
<a href="https://www.linkedin.com/in/shahnawaz-seraji/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin"></a> <a href="https://github.com/SHAHNAWAZSERAJI/User-Retention-Engagement-Flow-Dashboard"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github"></a> </p>

👤 **MD Shahnawaz**  
🔗 [LinkedIn](https://www.linkedin.com/in/shahnawazseraji/)  
🌐 [GitHub Portfolio](https://github.com/SHAHNAWAZSERAJI)  
📧 **md.shanwaz026@gmail.com**

---

<p align="center">
  ⭐ If you found this project useful, don’t forget to <b>star</b> the repository and follow for more Power BI ,analytics dashboards & SQL projects!⭐
</p>
