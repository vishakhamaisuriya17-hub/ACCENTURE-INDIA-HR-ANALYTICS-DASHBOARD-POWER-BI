# 📊 ACCENTURE INDIA – HR ANALYTICS DASHBOARD | POWER BI

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge)
![CSV](https://img.shields.io/badge/CSV-6C757D?style=for-the-badge)

📊 **Dashboard** · 👥 **Workforce** · 🚪 **Attrition** · 💰 **Salary** · 🏆 **Performance** · 🩺 **HR Health**

A five-page interactive Power BI report on workforce, attrition, compensation, performance and overall HR health. The report shows data as on **31 Dec 2025**.

> 📚 **Note:** This is a study project built on practice data. It is not an official Accenture report.

---

## 📑 Table of Contents
1. [Business Problem](#-business-problem)
2. [Dataset and Data Dictionary](#-dataset-and-data-dictionary)
3. [Data Cleaning and Transformation](#-data-cleaning-and-transformation)
4. [Data Model](#-data-model)
5. [Key DAX Measures](#-key-dax-measures)
    - [All Measures (33)](#-all-measures-33)
6. [Dashboard Pages](#-dashboard-pages)
    - [Workforce Overview](#1️⃣-workforce-overview)
    - [Attrition and Retention](#2️⃣-attrition-and-retention)
    - [Compensation and Salary](#3️⃣-compensation-and-salary)
    - [Performance and Promotion](#4️⃣-performance-and-promotion)
    - [Executive HR Summary](#5️⃣-executive-hr-summary)
7. [Insights and Recommendations](#-insights-and-recommendations)
8. [Project Structure](#-project-structure)
9. [How to Open and Use](#-how-to-open-and-use)
10. [Tools and Contact](#-tools-and-contact)

---

## 🎯 Business Problem

HR data is spread across employee, pay, performance, training, hiring and exit records. This dashboard brings it together to help answer:

- 👥 How is the workforce spread across departments, cities, job levels and gender?
- 🚪 Where is attrition happening?
- 💰 How does salary differ by department, job level, gender and location?
- 🏆 How are performance, promotions and training distributed?
- 🩺 How do departments compare on overall HR health?

---

## 🗂️ Dataset and Data Dictionary

11 CSV tables: 5 dimension tables and 6 fact tables.

| Table | Rows | Columns | What it holds |
|---|---:|---|---|
| `DimDate` | 1,461 | DateKey, Date, Year, Quarter, Month | Calendar, 2022–2025 |
| `DimDepartment` | 15 | DepartmentID, DepartmentName | Departments |
| `DimEmployee` | 50,000 | EmployeeID, EmployeeName, Gender, DepartmentID, LocationID, JobLevelID | Employee details |
| `DimJobLevel` | 10 | JobLevelID, JobLevel | Job levels |
| `DimLocation` | 12 | LocationID, City | Cities |
| `FactAttrition` | 8,000 | EmployeeID, EmployeeName, Gender, DepartmentID, LocationID, JobLevelID, AttritionReason | Employee exits |
| `FactCompensation` | 50,000 | EmployeeID, BaseSalary, Bonus, VariablePay | Pay |
| `FactPerformance` | 150,000 | EmployeeID, PerformanceRating, PromotedFlag, HighPerformerFlag | Performance records |
| `FactRecruitment` | 500,000 | CandidateID, EmployeeID, DateKey, DepartmentID, LocationID, Source, Stage | Hiring records |
| `FactTraining` | 250,000 | EmployeeID, CompletedFlag, CourseCategory | Training records |
| `FactWorkforce` | 50,000 | EmployeeID, CurrentSalary, TenureYears, YearsExperience, IsActive | Workforce status |

**Field notes**
- Columns ending in `Flag`, and `IsActive`: `1` means yes, `0` means no.
- `PerformanceRating`: 1 to 5.
- `LPA`: lakh rupees per annum. `Cr`: crore rupees.
- `FactWorkforce` also has two calculated columns in the model: `Salary (LPA)` and `Salary Range`.

---

## 🧹 Data Cleaning and Transformation

The only transformation done in **Power Query** was setting the **data type** of columns.

- ✅ No rows were removed.
- ✅ Blank `EmployeeID` values in `FactRecruitment` (374,892 of 500,000 rows, about 75%) were kept, so candidate counts stay complete.

---

## 🔗 Data Model

The model has dimension tables for date, department, employee, job level and location, linked to fact tables.

| From table | To table | Key column | Cardinality | Filter direction | Active |
|---|---|---|---|---|---|
| `DimEmployee` | `DimDepartment` | DepartmentID | Many to one | Single | ✅ |
| `DimEmployee` | `DimJobLevel` | JobLevelID | Many to one | Single | ✅ |
| `DimEmployee` | `DimLocation` | LocationID | Many to one | Single | ✅ |
| `DimEmployee` | `FactWorkforce` | EmployeeID | One to one | Both | ✅ |
| `DimEmployee` | `FactCompensation` | EmployeeID | One to one | Both | ✅ |
| `DimEmployee` | `FactAttrition` | EmployeeID | One to one | Both | ❌ Inactive |
| `FactAttrition` | `DimDepartment` | DepartmentID | Many to one | Single | ✅ |
| `FactAttrition` | `DimJobLevel` | JobLevelID | Many to one | Single | ✅ |
| `FactAttrition` | `DimLocation` | LocationID | Many to one | Single | ✅ |
| `FactPerformance` | `DimEmployee` | EmployeeID | Many to one | Single | ✅ |
| `FactTraining` | `DimEmployee` | EmployeeID | Many to one | Single | ✅ |
| `FactRecruitment` | `DimDate` | DateKey | Many to one | Single | ✅ |
| `FactRecruitment` | `DimDepartment` | DepartmentID | Many to one | Single | ✅ |
| `FactRecruitment` | `DimLocation` | LocationID | Many to one | Single | ✅ |

Power BI also created an automatic date table for `DimDate[Date]`.

---

## 🧮 Key DAX Measures

### 👥 Workforce
```dax
Total Employees = DISTINCTCOUNT(DimEmployee[EmployeeID])

Active Employees =
CALCULATE(DISTINCTCOUNT(FactWorkforce[EmployeeID]), FactWorkforce[IsActive] = 1)
```
💡 Counts all unique employees, and those marked active.

### 🚪 Attrition and Retention
```dax
Attrition Rate = DIVIDE([Total Attrition Employees], [Total Employees], 0)

Retained Rate % = DIVIDE([Total Retained], [Total Employees], 0)
```
💡 The share of employees who left, and the share who stayed. `Total Retained` is total employees minus attrition employees.

### 💰 Compensation
```dax
Total Payroll (Cr) =
DIVIDE(SUM(FactCompensation[BaseSalary]) + SUM(FactCompensation[VariablePay]), 10000000)

Average Salary(LPA) = DIVIDE(AVERAGE(FactCompensation[BaseSalary]), 100000)
```
💡 Payroll is base salary plus variable pay (bonus is not included). Average salary here uses base salary.

### 🏆 Performance and Training
```dax
Promotion Rate = DIVIDE([Promoted Employees], [Total Employees], 0)

Training Completion Rate =
DIVIDE(
    CALCULATE(COUNTROWS(FactTraining), FactTraining[CompletedFlag] = 1),
    COUNTROWS(FactTraining),
    0
)
```
💡 Promotion rate is the share of employees with at least one promotion flag. Training completion is the share of training records completed.

### 🩺 Health Score
```dax
Health Score =
VAR PerformanceScore = DIVIDE([Avg Performance Rating], 5, 0) * 100
VAR RetentionScore = (1 - [Attrition Rate]) * 100
VAR PromotionScore = MIN(DIVIDE([Promotion Rate], 0.10, 0), 1) * 100
RETURN
    (PerformanceScore * 0.40) + (RetentionScore * 0.30) + (PromotionScore * 0.30)
```
💡 A score out of 100: performance 40%, retention 30%, promotion 30%. The promotion part is full once the rate reaches 10%.

### 📋 All Measures (33)

<details>
<summary>Click to see the full list</summary>

| Measure | What it shows |
|---|---|
| `Data As On` | Latest date in the data |
| `Total Employees` | Unique employees |
| `Female Employees` | Count of female employees |
| `Female Workforce %` | Share of female employees |
| `Male Employees` | Total minus female |
| `Male Workforce %` | Share of male employees |
| `Gender Ratio` | Male : female |
| `% of Total` | Department share of employees |
| `Total Attrition Employees` | Employees who left |
| `Attrition Rate` | Share who left |
| `Total Retained` | Employees who stayed |
| `Retained Rate %` | Share who stayed |
| `Avg Exit Tenure` | Average tenure of leavers |
| `Total Payroll (Cr)` | Base plus variable pay, in crore |
| `Employees Covered` | Employees with pay records |
| `Average Salary(LPA)` | Average base salary |
| `Highest Salary (LPA)` | Highest base salary |
| `Median Salary (LPA)` | Middle base salary |
| `Minimum Salary (LPA)` | Lowest base salary |
| `AVG Performance Rating` | Average rating out of 5 |
| `Promotion Rate` | Share promoted |
| `Promoted Employees` | Employees with a promotion flag |
| `Total_Employees` | Employees with performance records |
| `High Performers` | Employees with a high performer flag |
| `High Performer Rate %` | Share of high performers |
| `Health Score` | Overall score out of 100 |
| `Total Candidate Count` | Unique candidates |
| `Total Hires` | Candidates at the Joined stage |
| `Training Completion Rate` | Share of training completed |
| `Active Employees` | Employees marked active |
| `Average Tenure` | Average years in the company |
| `Avg Experience (years)` | Average work experience |
| `Average Salary (LPA)` | Average current salary |

</details>

---

## 🖥️ Dashboard Pages

### 1️⃣ Workforce Overview
- **KPIs:** Total Employees, Active Employees, Attrition Rate, Average Tenure, Gender Ratio
- **Filters:** Year, Quarter, Gender, Department, Job Level, City

| Chart | What it shows |
|---|---|
| Employee Distribution by Department | Compares headcount across departments |
| Employee Distribution by Location | Shows where employees are, city-wise |
| Hiring Trend | Shows hires by year, quarter and month |
| Workforce Composition | Male and female split |
| Department-wise Workforce Summary | Headcount, attrition rate, share and experience per department |

![Workforce Overview](Screenshots/Workforce-overview-dashboard.png)

### 2️⃣ Attrition and Retention
- **KPIs:** Total Attrition Employees, Attrition Rate, Retained Rate %, Avg Exit Tenure
- **Filters:** Year, Department, Gender, Job Level, City

| Chart | What it shows |
|---|---|
| Attrition by Department | Number of exits in each department |
| Attrition by Location | Exits city-wise on a map |
| Attrition by Job Level | Exits at each job level |
| Retained Rate % and Total Retained | Retention compared across job levels |
| Attrition by Gender | Male and female share of exits |
| High-Risk Employee Segment Analysis | Treemap of exits by department |
| Attrition Detail by Department | Exits, attrition rate and exit tenure per department |

![Attrition and Retention](Screenshots/Attrition-retention-analysis.png)

### 3️⃣ Compensation and Salary
- **KPIs:** Total Payroll, Average, Highest and Median Salary, Employees Covered
- **Filters:** Gender, Department, City, Job Level

| Chart | What it shows |
|---|---|
| Salary Distribution | Number of employees in each salary range |
| Avg Salary by Department | Compares average pay across departments |
| Avg Salary by Job Level | Compares average pay across job levels |
| Salary vs Experience | Shows how salary relates to years of experience |
| Salary by Location | Salary city-wise on a map |
| Avg Salary by Gender | Compares male and female average pay |
| Compensation Summary | Payroll and salary range by department and job level |

![Compensation and Salary](Screenshots/Compensation-salary-analysis.png)

### 4️⃣ Performance and Promotion
- **KPIs:** Avg Performance Rating, Promotion Rate, High Performers, Training Completion Rate
- **Filters:** Gender, Department, City, Job Level

| Chart | What it shows |
|---|---|
| High Performers by Location | High performers city-wise |
| Performance Rating Distribution | Count of performance records at each rating, 1 to 5 |
| Promoted Employees by Department | Compares promotions across departments |
| High Performers by Department | Compares high performers across departments |
| Training Completion Analysis | Completed and not completed training |
| Performance and Promotion Summary | Ratings, promotions, training and high performers per department |

![Performance and Promotion](Screenshots/Performance-promotion-analytics.png)

### 5️⃣ Executive HR Summary
- **KPIs:** Total Employees, Attrition Rate, Average Salary, Promotion Rate, High Performers

| Chart | What it shows |
|---|---|
| Employee Lifecycle Funnel | Candidates at each stage, from Applied to Retained |
| Workforce Cost by Department | Treemap comparing salary cost |
| Attrition vs Average Salary | Compares both for each department |
| Employee Distribution by Location | Headcount city-wise |
| Department Health Scorecard | Attrition, salary, rating, promotion, training and Health Score |

![Executive HR Summary](Screenshots/Executive-HR-summary-dashboard.png)

---

## 💡 Insights and Recommendations

| 🔍 Insight | ✅ Suggested action |
|---|---|
| Attrition is **16.0%** (8,000 of 50,000 employees). | Track it regularly and review exit reasons. |
| Department attrition is highest in **Finance (16.8%)** and lowest in **Analytics (15.2%)**. | Compare practices between the two teams before deciding on changes. |
| Retention by job level ranges from **82.8% (Consultant)** to **84.8% (Director)**. | Check career growth paths, starting with Consultants. |
| The gender ratio is **61 : 39** (male : female). | Review gender balance by department and job level. |
| **SAP** has the most high performers (1,582) and **Analytics** the fewest (1,453). | Compare these using rates too, as department sizes differ. |
| Training completion is **92.01%**. | Follow up on incomplete training. |

### 📌 Known Limitations
- The two salary measures use different columns: `BaseSalary` (26.48 LPA) and `CurrentSalary` (31.45 LPA).
- Most employees listed in `FactAttrition` are still marked active in `FactWorkforce`.
- `DimDate` is linked only to `FactRecruitment`, so date filters do not filter attrition records directly.
- The `Gender` slicer on the Attrition page does not filter attrition counts, because the `DimEmployee` – `FactAttrition` relationship is inactive.
- Some candidates at the `Joined` stage have no `EmployeeID`.
- Since all departments shown are above a 10% promotion rate, promotion does not separate their Health Scores.

---

## 📁 Project Structure

```
├── README.md
├── Accunture_India_Workforce_Overview_project.pbix
├── All Csv Files/
│   ├── DimDate.csv
│   ├── DimDepartment.csv
│   ├── DimEmployee.csv
│   ├── DimJobLevel.csv
│   ├── DimLocation.csv
│   ├── FactAttrition.csv
│   ├── FactCompensation.csv
│   ├── FactPerformance.csv
│   ├── FactRecruitment.csv
│   ├── FactTraining.csv
│   └── FactWorkforce.csv
└── Screenshots/
    ├── Workforce-overview-dashboard.png
    ├── Attrition-retention-analysis.png
    ├── Compensation-salary-analysis.png
    ├── Performance-promotion-analytics.png
    └── Executive-HR-summary-dashboard.png
```

---

## 🚀 How to Open and Use

1. Install **Power BI Desktop** (Windows).
2. Download or clone this repository.
3. Open `Accunture_India_Workforce_Overview_project.pbix`.
4. Use the left-side buttons to move between pages. In Power BI Desktop, hold **Ctrl** while clicking.
5. Use the slicers to filter the pages.
6. To refresh data, update the CSV file paths under **Transform data → Data source settings**.

🌐 Map visuals need an internet connection.

---

## 🛠️ Tools and Contact

**Tools:** 📊 Power BI Desktop · 🧮 DAX · 🧹 Power Query · 📄 CSV

**Author:** Vishakha Maisuriya

📧 Email: [vishakhamaisuriya17@gmail.com](mailto:vishakhamaisuriya17@gmail.com)  
💼 LinkedIn: [vishakha-maisuriya](https://www.linkedin.com/in/vishakha-maisuriya-a41250454)  
🐙 GitHub: [vishakhamaisuriya17-hub](https://github.com/vishakhamaisuriya17-hub)

---

⭐ If you found this project useful, consider giving it a star!
