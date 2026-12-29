# 👥 HR Analytics Dashboard: Employee Attrition Analysis (Excel)

An interactive Excel dashboard that analyses 4,653 employee records across cities, education levels, payment tiers, genders, age groups and joining years to understand why employees leave and where the business should focus retention efforts.

---

## 🎯 Objectives

- Clean and prepare raw employee data for analysis.
- Measure the overall attrition and retention rates.
- Identify which cities, payment tiers, education levels and age groups have the highest attrition.
- Compare attrition between male and female employees.
- Understand how joining year, experience and bench history relate to employees leaving.
- Help HR decide where to focus retention strategies, pay reviews and hiring.

---

## 📁 Dataset Used

- **File:** [Employee.xlsx](https://github.com/hrrana2611-coder/Data-Analysis-Dashboard-Project-5/blob/main/Employee.xlsx)
- **Size:** 4,653 employee records, 11 columns, no missing values

---

## ❓ Questions / KPIs Solved

1. How many employees are there in total? **(4,653)**
2. How many employees were retained and how many left? **(3,053 retained, 1,600 left)**
3. What are the attrition and retention rates? **(34.39% and 65.61%)**
4. Which city has the highest attrition?
5. How does attrition vary by payment tier?
6. How does attrition differ between male and female employees?
7. How does attrition vary by education level?
8. Which age group leaves the most?
9. How does average experience differ across payment tiers?
10. How many employees joined each year, by city?

---

## 💡 Key Insights

- **Overall attrition:** **34.39%** (1,600 of 4,653 employees left), with a retention rate of 65.61%.
- **City:** **Pune has the highest attrition (50.4%)**, followed by New Delhi (31.6%) and Bangalore (26.7%). Bangalore has the largest workforce (2,228 employees) and the lowest attrition.
- **Gender:** female employees leave far more often (**47.1%**) than male employees (**25.8%**). The gap is widest in Pune, where female attrition is **82.4%** against 22.0% for men.
- **Payment tier:** **Tier 2 has the highest attrition (59.9%)**, compared with 36.6% in Tier 1 and 27.5% in Tier 3. Tier 3 holds most employees (3,492).
- **Education:** employees with a **Masters** degree leave the most (48.8%), against 31.4% for Bachelors and 25.1% for PHD.
- **Age group:** **young employees (15–25)** have the highest attrition (40.4%), then adults aged 25–40 (33.0%) and elders aged 40+ (28.0%).
- **Bench history:** employees who were ever benched leave more often (45.4%) than those who weren't (33.1%).
- **Joining year:** **2017** is the largest hiring year (1,108 employees, mostly in New Delhi). The **2018 joiners show almost total attrition (98.6%)**, which stands out from every other year (22–41%).
- **Experience:** average experience in the current domain is about 2.9 years, and is similar across all payment tiers.

---

## ⚙️ Process of the Project

1. **Data Collection:** Loaded the raw employee dataset into Excel.
2. **Data Cleaning:** Checked for missing values and fixed data types (none were missing).
3. **Data Preparation:** Created helper columns such as `Emloyee Age Category` (Young, Adult, Elder) and `Employee Status` (Retention or Attrition).
4. **Pivot Tables:** Built pivot tables for attrition by city, payment tier, gender, education, age group and joining year.
5. **KPI Calculation:** Calculated total employees, retained employees, employees left, attrition rate and retention rate.
6. **Dashboard Creation:** Combined the pivot tables, KPI cards and charts into one interactive dashboard.
7. **Insight Generation:** Interpreted the results to draw HR recommendations.

---

## 🖼️ Dashboard Preview

*Dashboard image: [HR Analytics Dashboard.png](https://github.com/hrrana2611-coder/Data-Analysis-Dashboard-Project-5/blob/main/HR%20Analytics%20Dashboard.png)*

---

## ✅ Conclusion

About **one in three employees (34.39%) has left the company**, and attrition is concentrated in specific groups: Pune, Tier 2 pay, female employees, Masters graduates and young employees. The sharpest gap is female attrition in Pune (82.4%), and the 2018 joining cohort shows an unusually high exit rate. These groups are where retention efforts will have the most impact.

**Recommendations:**
- Investigate the reasons for high attrition in Pune, especially among female employees, through exit interviews and surveys.
- Review pay and growth paths for Tier 2 employees, who leave the most.
- Create career-growth programs for Masters graduates and young employees.
- Reduce bench time and give benched employees clearer project plans, since they leave more often.
- Review how the 2018 cohort was hired and onboarded, and check that data for errors.
- Track attrition by segment regularly so problems are caught early.

---

## 👤 Author

**Harsh Rana**
GitHub: [@hrrana2611-coder](https://github.com/hrrana2611-coder)

⭐ If you found this project useful, consider giving the repository a star!
