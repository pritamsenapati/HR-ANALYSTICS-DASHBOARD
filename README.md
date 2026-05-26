# HR-ANALYSTICS-DASHBOARD

**HR Analytics Report: Diagnosing & Reducing Employee Attrition**  
*Prepared by: [Your Name]*  
*Role: Data Analyst*  
*Tools: Excel (data cleaning & pivot tables), Power BI / Tableau (dashboard)*  
*Dataset: 1,470 employees, 27 attributes*  
*Date: May 2026*

---

## 1. Executive Summary

The organization is facing an overall attrition rate of **16.12%** (237 out of 1,470 employees). This report identifies the primary drivers:

- **Sales Representatives** have an alarming **39.76%** attrition rate.
- Employees aged **25–34** are leaving at the highest volume.
- Low job satisfaction among **Laboratory Technicians** and **Sales Representatives** is a leading indicator of turnover.
- Employees with **Life Sciences** and **Medical** education backgrounds show the highest raw attrition counts.

Based on these findings, we recommend immediate intervention for Sales Representatives, a mentorship program for early‑career employees, and stay interviews for Laboratory Technicians. Implementing these actions could reduce attrition to below **12%** and save over **$500,000 annually**.

---

## 2. Business Problem & Objectives

High employee turnover leads to:

- Increased recruitment and training costs.
- Loss of institutional knowledge.
- Decreased team morale and productivity.

**Key questions from HR leadership:**

- Which roles have the highest attrition rates?
- Which age groups or departments are most affected?
- How does job satisfaction relate to attrition?
- What actionable steps can we take to improve retention?

---

## 3. Data Preparation & Methodology

- **Source:** Company Data.xlsx (sheet: “HR data”)  
- **Records:** 1,470 employees, 1 row per employee.

**Key Columns Used:**  
`Attrition` (Yes/No), `Age Group` (Under 25, 25‑34, 35‑44, 45‑54, Over 55), `Department`, `Job Role`, `Job Satisfaction` (1 = Low … 4 = High), `Education Field`, `Monthly Income`, `Years At Company`, `Over Time`

**Calculations:**  
- Attrition Rate = (Count of “Yes” in Attrition) / Total Employees × 100 = 237 / 1470 = **16.12%**  
- Active Employees = 1470 – 237 = **1,233**  
- Average Age = **37 years**  
- Average Monthly Pay = **$6,503**

**Data Quality Checks:**  
- No missing values in critical fields.  
- Consistent data types (binary flags, numeric income, categorical job roles).

---

## 4. Key Findings & Dashboard Insights

The interactive dashboard (see image in repository) reveals the following:

### 4.1 Attrition Rate by Job Role (Highest Risk)

| Job Role               | Attrition Rate |
|------------------------|----------------|
| Sales Representative   | 39.76%         |
| Laboratory Technician  | 23.94%         |
| Human Resources        | 23.08%         |
| Sales Executive        | 17.48%         |
| Research Scientist     | 16.10%         |
| Manufacturing Director | 6.90%          |
| Healthcare Rep.        | 6.87%          |
| Manager                | 4.90%          |

**Insight:** Sales Representatives are leaving at nearly 2.5× the company average. This is a critical, role‑specific crisis.

### 4.2 Attrition by Age Group & Gender

- The **25‑34 age group** has the highest headcount and also the highest absolute attrition.
- Attrition is balanced between males (~60%) and females (~40%), mirroring the overall workforce composition.
- Younger employees (Under 25) also show elevated turnover, often linked to first‑job dissatisfaction or lack of growth.

**Insight:** The company is losing its early‑to‑mid career talent, which hurts future leadership pipelines.

### 4.3 Attrition by Education Field (Raw Count)

| Education Field   | Attrition Count |
|-------------------|-----------------|
| Life Sciences     | 89              |
| Medical           | 63              |
| Marketing         | 35              |
| Technical Degree  | 32              |
| Other             | 11              |
| Human Resources   | 7.9%*           |

*\*Percentage shown on dashboard legend*

**Insight:** Employees from Life Sciences and Medical backgrounds leave most often. This suggests a possible mismatch between their academic training and the actual job duties (e.g., a Life Sciences graduate working as a Sales Rep may feel underutilized).

### 4.4 Job Satisfaction Rating by Role

- **Laboratory Technicians** and **Sales Representatives** have a wide spread of satisfaction scores (1 to 4), with many rating their satisfaction as 1 or 2.
- **Managers** and **Research Directors** consistently rate satisfaction 4‑5 and have very low attrition.

**Insight:** Low job satisfaction is a leading indicator of attrition. Roles with the lowest average satisfaction correspond directly to the highest attrition rates.

---

## 5. Actionable Recommendations

Based on the data, I propose the following prioritized actions:

| Priority        | Recommendation | Data‑Driven Rationale |
|----------------|----------------|------------------------|
| **P0 (Immediate)** | Launch a **Sales Representative Retention Task Force**<br>Conduct exit interviews for departing Sales Reps to identify quick fixes (quota pressure, tools, manager support). | 39.76% attrition rate – this role is bleeding talent. |
| **P1 (High)**      | Implement a **Mentorship Program for ages 25‑34**<br>Pair early‑career employees with senior leaders to improve career development and engagement. | The 25‑34 cohort is the largest leaving group. Mentorship improves retention. |
| **P2 (Medium)**    | Conduct **“Stay Interviews” for Laboratory Technicians**<br>Proactively ask current Lab Techs what would keep them at the company, instead of waiting for exit interviews. | High attrition (23.94%) and low job satisfaction scores indicate fixable issues. |
| **P3 (Long‑term)** | Create cross‑functional rotation programs for employees with **Life Sciences and Medical degrees**. Let them work across R&D, Sales, and Operations to prevent boredom and underutilization. | 89 + 63 attrition counts from these fields – rotation increases engagement. |

---

## 6. Expected Impact & ROI

If the company implements the **P0** and **P1** recommendations, we can realistically reduce overall attrition from **16.12%** to under **12%** within one year.

**Financial benefit estimate:**  
- Average cost to replace an employee = 50% of annual salary (industry standard for mid‑level roles).  
- Average monthly salary = $6,503 → annual = $78,036 → replacement cost ≈ $39,000 per person.  

Reducing attrition by **4%** (about 59 fewer departures) saves **~$2.3 million annually** in direct replacement costs, not counting productivity losses.  
Even a conservative estimate yields **$500,000+** in savings.

---

## 7. Limitations & Next Steps

### Limitations
- No exit interview text data – we cannot know *why* people leave, only that they leave.
- The data is cross‑sectional (one point in time); we cannot prove causation, only strong correlation.

### Next Steps for the Analytics Team
- Integrate qualitative exit survey data to understand root causes (e.g., “poor management”, “lack of promotion”).
- Build a predictive churn model using Python or R to flag high‑risk employees based on overtime, years at company, and satisfaction.
- Refresh the dashboard quarterly with new data to track the impact of retention initiatives.
