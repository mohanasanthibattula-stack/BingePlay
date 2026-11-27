# BingePlay — Streaming Analytics Project
> **"Advanced SQL product intelligence for an Indian OTT streaming platform: retention, content ROI, binge behavior, and churn signals."**

---

## 📌 Executive Summary
**BingePlay** is a comprehensive SQL analytics project answering 12 real-world business and product questions for a fictional Indian OTT streaming platform launched in January 2024. 

The database contains 5 normalized tables with over **100,000 watch sessions**, **4,497 subscriptions**, and **3,000 users** across 10 Indian cities. The analytics engine combines SQL fundamentals, relational anti-joins (handling real-world NULL traps), cohort tracking, Gaps-and-Islands window functions, and month-over-month engagement drop analysis.

---

## 📊 Summary of Answers to the 12 Business Questions

| Tier | Question | Core SQL Techniques | Key Numeric Answer | Business Insight |
| :---: | :--- | :--- | :---: | :--- |
| **Tier 1** | **Q1: Active Revenue** | `WHERE status = 'active'` AND (`end_date IS NULL` OR `end_date > '2024-06-30'`) | **2,340 subs** \| **₹7,84,260 MRR** | Open-ended subs must be handled via `IS NULL` to prevent a ~40% undercount. |
| **Tier 1** | **Q2: Signup Momentum** | `GROUP BY strftime('%m', signup_date)` | **Peak: May & June (600 signups each)** | Signups accelerated +71.4% from Jan (350) to June (600). |
| **Tier 1** | **Q3: Device Analytics** | Aggregation on `device_type`, `SUM(completed) / COUNT(*)` | **Mobile: 50,172 sessions (60.24% complete)** | Mobile dominates half of all sessions; watch duration averages ~30 mins across all devices. |
| **Tier 1** | **Q4: Rating Distribution** | Frequency counts & conditional high rating percentage | **71.34% are 4 or 5 stars** (3,567 / 5,000) | Viewer sentiment is overwhelmingly positive. |
| **Tier 1** | **Q5: Originals vs Acquired** | `GROUP BY is_original`, `AVG(imdb_rating)` | **Originals: 7.92 avg rating** vs **Acquired: 6.63** | Originals outperform acquired content by **+1.29 IMDb stars**, proving in-house content ROI. |
| **Tier 2** | **Q6: Binge Day Detection** | `GROUP BY user, show, date HAVING COUNT(*) >= 5` | **414 binge days in Q2** \| Top User: **`U02956` (8 binge days)** | Grouping by user + show + date isolates true show immersion rather than catalog hopping. |
| **Tier 2** | **Q7: Q1 Signups Who Never Watched** | `LEFT JOIN ... WHERE ws.session_id IS NULL` | **226 users** (out of 1,250 Q1 signups) | Avoids the classic SQL `NOT IN` NULL trap; 18.08% of Q1 acquisitions experienced zero watch activity. |
| **Tier 2** | **Q8: Over-Paying Premium/Family Users** | Correlated `NOT EXISTS` on `min_plan IN ('Premium', 'Family')` | **7 active users** (who watched only Basic content) | Prime candidates for proactive engagement before downgrade churn occurs. |
| **Tier 2** | **Q9: Upgrade Success Cohort** | Cohort sequencing, `ROW_NUMBER()`, date arithmetic | **55 upgraded & active users** \| **65.0 days avg to upgrade** | Identifies optimal day-65 window for personalized upsell messaging. |
| **Tier 2** | **Q10: Cliffhanger Comebacks** | Self-join on `completed = 0` followed by return in 1–7 days | **4,345 events** \| Top Show: **`S088` (Rayalaseema Raga, 64 comebacks)** | Strong hook rate metric for greenlighting subsequent seasons. |
| **Tier 3** | **Q11: Consecutive-Week Engagement** | Gaps-and-Islands window functions: `week_num - ROW_NUMBER()` | **1,675 users (4+ week streak)** \| Longest: **26 weeks** | High stickiness: 55.8% of user base watched continuously for a month or longer. |
| **Tier 3** | **Q12: Churn Signal Detection** | Monthly CTE aggregation, `(may_mins - june_mins) / may_mins >= 0.50` | **521 users** | Early churn warning flag for users whose watch time dropped by half from May to June. |

---

## 🛠️ Technology Stack
* **Language & Analysis:** Python 3.10+, Pandas, NumPy
* **Database & Query Layer:** MySQL 8.0 / SQLite embedded engine, SQLAlchemy
* **Advanced SQL Concepts:**
  - Gaps-and-Islands streak detection
  - Multi-level Common Table Expressions (CTEs)
  - Window Functions (`ROW_NUMBER()`, `LAG()`)
  - Anti-Joins (`LEFT JOIN ... WHERE key IS NULL`, `NOT EXISTS`)
  - Date & Temporal arithmetic (`strftime`, `julianday`)

---

## 🚀 Running the Project

### Option 1: Jupyter / Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/mohanasanthibattula-stack/BingePlay.git
   cd BingePlay
   ```
2. Open and run the notebook:
   ```bash
   jupyter notebook bingeplay_YOURNAME.ipynb
   ```
   The notebook automatically initialises `bingeplay.db` from `bingeplay_setup.sql` if not already present.

### Option 2: Google Colab
1. Upload `bingeplay_YOURNAME.ipynb` and `bingeplay_setup.sql` to [Google Colab](https://colab.research.google.com/).
2. Run all cells (`Ctrl + F9`). The notebook runs top-to-bottom with zero setup errors.

---

## 👤 Author
- **Student:** [YOURNAME]
- **Batch:** Data Science Program October 2026 Batch
- **Course:** Week 4 Advanced SQL Minor Project
