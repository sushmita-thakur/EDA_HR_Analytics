# 📊 HR Analytics — Exploratory Data Analysis (EDA)

An end-to-end Exploratory Data Analysis (EDA) project on the **HR Dataset (`HRDataset_v14`)** using Python (`Pandas`, `NumPy`, `Matplotlib`, and `Seaborn`). This analysis explores employee demographics, compensation structure, performance distribution, engagement, satisfaction, and attrition drivers to surface actionable HR insights.

---

## 📁 Dataset Overview

* **Source File:** `HRDataset_v14.csv`
* **Shape:** `311` rows × `36` columns (1 employee record per row, `0` duplicate records)
* **Key Feature Categories:**
  * **Demographics:** `Employee_Name`, `EmpID`, `Sex`, `GenderID`, `MaritalDesc`, `MarriedID`, `DOB`, `State`, `RaceDesc`, `CitizenDesc`
  * **Employment & Org Structure:** `Department`, `Position`, `ManagerName`, `RecruitmentSource`, `DateofHire`, `EmploymentStatus`, `Termd`, `DateofTermination`, `TermReason`
  * **Compensation & Workload:** `Salary`, `SpecialProjectsCount`, `Absences`, `DaysLateLast30`
  * **Performance & Engagement:** `PerformanceScore`, `EngagementSurvey` (1–5 scale), `EmpSatisfaction` (1–5 scale)

---

## 🛠️ Project Workflow

1. **Step 1 — Data Ingestion:** Loaded the CSV dataset into a Pandas DataFrame and configured visualization and warning settings.
2. **Step 2 — Data Preparation & Cleaning:**
   * Inspected schema, data types (`int64`, `float64`, `str`), and summary statistics.
   * Audited missing values: `DateofTermination` had `207` nulls (active employees) and `ManagerID` had `8` nulls.
   * Verified uniqueness (`0` duplicate rows found).
3. **Step 3 — Univariate & Multivariate EDA:**
   * Statistical profiling (`describe()`, `value_counts()`, `groupby()`, and `agg()`).
   * Visual analysis using bar charts, horizontal bar charts, stem plots, line plots, boxplots, and grouped countplots.

---

## 🔍 Key Analytical Insights

### 1. Compensation & Salary Distribution
* **Significant Pay Disparity (~5.5x Gap):** The highest salary reaches **$250,000** (`Executive Office`), while entry-level/lowest salaries cluster tightly around **$45,046–$46,430**.
* **Department Pay Breakdown:**
  * **Executive Office** leads at **$250,000**.
  * **Software Engineering** (median ~**$96,000**) and **IT/IS** (median ~**$92,000**, with outliers up to **$220,450**) offer the highest typical pay among operational departments.
  * **Production** has the lowest median pay (~**$60,000**), though a few outliers reach **$170,500**.
* **Gender Pay Comparison:** Median salaries are closely aligned across genders, with Male employees at **$63,353.00** and Female employees at **$62,066.50**.

### 2. Performance & Special Projects
* **Majority Meet Expectations:** **243 employees (78.1%)** hold a `Fully Meets` rating, while **37 (11.9%)** `Exceeds` expectations.
* **Low Severe Underperformance:** Only **18 employees** are rated `Needs Improvement` and **13 employees (4.2%)** are on a **Performance Improvement Plan (PIP)** requiring targeted coaching.
* **Special Projects:** **70 employees** are actively assigned to special projects (up to 8 projects per person), while **241 employees** have `0` special projects. Total special projects are balanced across gender (`196` Male vs. `183` Female).

### 3. Employee Satisfaction & Engagement
* **Positive Satisfaction Ratings:** On a 1–5 scale, **300 out of 311 employees (96.5%)** rated their satisfaction between `3` and `5` (`3`: 108, `5`: 98, `4`: 94), while only **11 employees** gave low ratings (`1` or `2`).
* **Engagement by Department:**
  * **Executive Office** (`4.83`) and **Admin Offices** (`4.39`) report the highest average engagement scores.
  * **Sales** (`3.82`) has the lowest department-level engagement score.
* **Engagement by Role:** Technical and senior roles such as *Enterprise Architect*, *Network Engineer*, *Sr. DBA*, and *Principal Data Architect* score near **5.0**, whereas *Shared Services Manager* drops to **~2.4**.

### 4. Workforce Demographics & Recruitment
* **Marital Status & Gender:** `Single` (`137`) and `Married` (`124`) employees form the bulk of the workforce, with Female employees outnumbering Male employees in both categories (`187` unmarried vs. `124` married overall).
* **Top Hiring Channels:** **Indeed** is the #1 recruitment source, followed by **LinkedIn** and **Google Search**.

### 5. Attendance & Attrition (`Termd == 1`)
* **Absences:** Average absences are nearly identical between Female (`10.26` days) and Male (`10.21` days) employees. **Production** logs the highest total absences (`2,120` days) due to its large headcount, and **4.5%** of employees hit the maximum of `20` absences.
* **Primary Termination Drivers (104 Terminated Employees):**
  1. **Another position:** `20` employees
  2. **Unhappy:** `14` employees
  3. **More money:** `11` employees
  4. **Career change:** `9` employees
  5. **Hours:** `8` employees

---

## 📊 Summary Metrics by Department

| Department | Total Absences | Avg Engagement Score (1–5) |
| :--- | :---: | :---: |
| **Executive Office** | 10 | 4.83 |
| **Admin Offices** | 78 | 4.39 |
| **IT/IS** | 522 | 4.15 |
| **Production** | 2,120 | 4.13 |
| **Software Engineering** | 96 | 4.06 |
| **Sales** | 358 | 3.82 |

---

## 💡 Strategic HR Recommendations

1. **Retention & Compensation Review:** Since *Another position* (`20`), *Unhappy* (`14`), and *More money* (`11`) account for over **43%** of all terminations, conduct market benchmarking for underpaid roles and exit-interview follow-ups.
2. **Targeted Engagement Support:** Focus manager check-ins on **Sales** (`3.82` avg engagement) and low-scoring leadership roles like *Shared Services Manager* (`~2.4`) to prevent turnover.
3. **PIP Coaching Program:** Provide structured 30-60-90 day support plans for the **13 employees on PIP** and **18 in Needs Improvement**.
4. **Optimize Hiring Spend:** Double down on high-performing channels (**Indeed**, **LinkedIn**, and **Employee Referrals**) while auditing ROI on low-yield recruitment sources.

---

## 🧰 Tech Stack

* **Language:** Python 3
* **Libraries:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`
* **Environment:** Jupyter Notebook / VS Code

---

## 🚀 How to Run

1. Clone this repository or download the `.ipynb` notebook and `HRDataset_v14.csv`.
2. Install required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn