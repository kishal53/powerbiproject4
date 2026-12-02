👥 Accenture India — HR Workforce, Attrition, Compensation & Performance Analytics Dashboard
Power BI-Based HR Data Modelling, DAX KPI Analysis, Visualisation & Interactive Reporting Project

"Turn raw people data into clear insights and smarter decisions."

Author: Gosai Kishal
Project File: pr_4.pbix

📋 Table of Contents
📌 Overview
🎯 Problem Statement
✨ Key Features
🏗️ Project Structure
🔄 Project Workflow
📥 Part A — Dataset & Preparation
📊 Part B — Analysis, Visualisation & Dashboard
🛠️ Tech Stack
📈 Results & Insights
🚀 How to Use
🏆 Advantages
👤 Author
🙏 Acknowledgements
🔗 Project Files
📸 Screenshots
📌 Overview

The Accenture India HR Analytics Dashboard is an interactive five-page Microsoft Power BI report built on a synthetic HR dataset of 50,000 employees across 15 departments, 10 job levels and 12 cities.

It covers workforce overview, attrition and retention, compensation, performance and promotion, and a one-page executive summary with a recruitment funnel and a custom Health Score.

This project demonstrates how to:

Model HR data with dimension and fact tables.
Build DAX measures for headcount, attrition, retention, tenure, payroll, salary, promotion and training.
Use a custom Health Score that blends attrition, performance, promotion and training.
Build funnel, scatter, treemap, map, donut, matrix and table visuals.
Create a left-hand navigation menu with page buttons and a Clear Filter button.
Write a Key Insights panel on the analysis pages.
🎯 Problem Statement

Objective: Analyse an organisation's workforce data to understand headcount, hiring, attrition, pay and performance, and present the findings in an interactive Power BI dashboard.

Task	Skills Tested	Project Implementation
1. Dataset Import	Multi-file CSV loading	11 CSV tables loaded (dimensions, facts, date)
2. Data Preparation	Power Query	Promoted headers, typed columns, built date key and training/salary helper columns
3. Data Modelling	Relationships	DimEmployee linked to department, job level, location and all fact tables
4. Workforce Overview	KPI cards, distribution	Employees, tenure, attrition, gender ratio, hiring trend, location map
5. Attrition & Retention	Root-cause analysis	Attrition by department, reason, job level, gender, location
6. Compensation	Pay analysis	Payroll, average/median/highest salary, salary bands, scatter
7. Performance & Promotion	Talent analytics	Ratings, promotion rate, high performers, training completion, scorecard
8. Executive Summary	Combined view	KPI cards, funnel, treemap, scatter, department scorecard
✨ Key Features
Feature	Description
👥 Total Employees	Distinct employee count
📉 Attrition Rate / Retention Rate	Share of employees who left / stayed
⏳ Average Tenure & Exit Tenure	Years in the organisation
🚻 Gender Ratio	Male / Female split
📈 Hiring Trend	Joined candidates over time
🗺️ Employee Distribution by Location	Map by city
🧭 Attrition Reasons	Column chart (salary, relocation, growth, etc.)
🏢 Attrition by Department / Job Level	Bar and line charts
💰 Total Payroll	Base + Bonus + Variable Pay
💵 Average, Median, Highest Salary	In ₹ LPA
📊 Salary Distribution (LPA)	Salary bands and scatter of base vs bonus
🏅 Promotion Rate / High Performers	Talent KPIs
🎓 Training Completion	Completed vs Pending by gender
📋 Talent Scorecard	Matrix by department and job level
🔻 Recruitment Funnel	Applied → Interviewed → Offered → Joined → Retained
❤️ Health Score	Weighted score: attrition 40%, rating 25%, training 20%, promotion 15%
🔀 Navigation + Clear Filter	Side menu and Clear All Slicers button
🏗️ Project Structure
📦 accenture-hr-dashboard/
│
├── 📄 pr_4.pbix                           ← Main Power BI report
│   ├── Page 1 (Workforce Overview)        ← Headcount, tenure, attrition, hiring, location
│   ├── Page 2 (Attrition & Retention)     ← Reasons, department, job level, gender, location
│   ├── Page 3 (Compensation Analytics)    ← Payroll, salary bands, scatter, summary table
│   ├── Page 4 (Performance & Promotion)   ← Ratings, promotion, training, talent scorecard
│   └── Page 5 (Executive Summary)         ← KPIs, funnel, cost, health score
│
├── 📁 Dataset/                            ← Source CSV files (not embedded)
│
└── 📄 README.md                           ← Project documentation
Report Pages
Page	Title on Report	Contents
1	Workforce Overview Dashboard	Total/Active Employees, Average Tenure, Attrition Rate, Gender Ratio; employees by department; hiring trend; gender donut; location map; workforce summary table
2	Attrition and Retention Analysis	Total Attrition, Attrition Rate, Retention Rate, Average Exit Tenure; reasons; by department, job level, gender; location map; high-risk treemap
3	Compensation Analytics	Total Payroll, Average / Median / Highest Salary; salary by job level, department, gender, location; salary bands; scatter; compensation table
4	Performance and Promotion Analytics	Promotion Rate, High Performers, Training Completion %, Avg Rating; rating distribution; promotion by department and trend; training donut; talent scorecard
5	Executive Summary	Employees, Attrition, Promotion, High Performers, Average Salary; recruitment funnel; workforce cost treemap; attrition vs salary scatter; department scorecard with Health Score
🔄 Project Workflow
 11 CSV Source Files
        │
        ▼
 Power Query (headers, types, helper columns)
        │
        ▼
 Data Model
 (DimEmployee at the centre of Dim + Fact tables)
        │
        ▼
 DAX Measures
        │
        ├────────┬────────┬────────┬────────┐
        ▼        ▼        ▼        ▼        ▼
   Workforce  Attrition  Compen-  Perfor-  Executive
   Overview   & Retention sation   mance    Summary
        │        │        │        │        │
        └────────┴────────┼────────┴────────┘
                          ▼
              Interactive 5-Page Dashboard
📥 Part A — Dataset & Preparation
📝 1. Dataset
Table	Rows	Purpose
DimEmployee	50,000	Employee, gender, department, location, job level
DimDepartment	15	Technology, Consulting, Operations, Strategy, Finance, HR, Marketing, Data Science, Cloud, Cyber Security, SAP, AI & ML, Legal, Analytics, PMO
DimJobLevel	10	Intern → Analyst → … → Director → Partner
DimLocation	12	Bengaluru, Hyderabad, Pune, Mumbai, Chennai, Gurugram, Noida, Kolkata, Ahmedabad, Jaipur, Kochi, Indore
FactWorkforce	50,000	Current salary, tenure, years of experience, active flag
FactAttrition	8,000	Employees who left, with attrition reason
FactCompensation	50,000	Base salary, bonus, variable pay, salary band
FactPerformance	150,000	Performance rating, promoted flag, high-performer flag
FactTraining	250,000	Course category, completed flag
FactRecruitment	500,000	Candidate, stage (Applied → Retained), source
DimDate	–	Calendar table
🧹 2. Data Preparation (Power Query)
Promoted headers and set data types on every table.
FactRecruitment: replaced values, duplicated the date column, converted it with a locale, and renamed it.
Added calculated columns: Salary Band (0–3, 3–6, 6–9, 9–12, 12–15 LPA …) on FactCompensation and Training Status (Completed / Pending) on FactTraining.
🔗 3. Data Model Relationships
From	To	Type
FactPerformance, FactTraining, FactRecruitment → EmployeeID	DimEmployee	Many-to-one
DimEmployee ↔ FactWorkforce, FactCompensation, FactAttrition (EmployeeID)	–	One-to-one
DimEmployee, FactRecruitment, FactAttrition → DepartmentID	DimDepartment	Many-to-one
DimEmployee → JobLevelID	DimJobLevel	Many-to-one
DimEmployee, FactRecruitment → LocationID	DimLocation	Many-to-one
FactRecruitment[DateKey]	DimDate	Many-to-one
📊 Part B — Analysis, Visualisation & Dashboard
💳 4. Key DAX Measures
Measure	Logic
Total Employees	DISTINCTCOUNT(EmployeeID)
Attrition Rate	Distinct attrited employees ÷ total employees
Retention Rate	1 − Attrition Rate
Average Tenure	AVERAGE(TenureYears)
Average Exit Tenure	Average tenure of employees in FactAttrition (TREATAS)
Total Hires	Distinct candidates at stage "Joined"
Total Payroll	Base + Bonus + Variable Pay, in ₹ Cr
Average / Median / Highest Salary	Base salary, shown in ₹ LPA
Promotion Rate	Distinct promoted employees ÷ distinct employees rated
Avg Performance Rating	AVERAGE(PerformanceRating)
Training Completion %	Employees with a completed course ÷ employees in training
Workforce Cost Cr	Total compensation ÷ 10,000,000
Health Score	(1 − Attrition)×40 + (Rating÷5)×25 + Promotion×15 + Training×20
📉 5. Charts & Visuals
Page	Visuals
1	Column (employees by department), Line (hiring trend), Donut (gender), Map (location), Table (workforce summary)
2	Column (attrition reasons), Bar (by department), Line (by job level), Donut (by gender), Map, Treemap, Table
3	Column (salary by job level), Bar (by department), Column (salary bands), Donut (by gender), Map, Scatter (base vs bonus), Table
4	Column (rating distribution), Bar (promotion by department), Line (promotion trend), Donut (training), Map, Matrix (talent scorecard)
5	Funnel (recruitment), Treemap (workforce cost), Scatter (attrition % vs salary), Map, Table (department scorecard)
🎚️ 6. Filters & Interactivity
Slicers (dropdown): Year, Quarter, Department, Job Level, City, Gender, Course Category.
Left navigation menu: Executive Summary, Workforce Overview, Attrition & Retention, Compensation Analytics, Performance & Promotion.
Clear Filter button on every page.
Date stamp: "Date as on: 26-Nov-2026".
🛠️ Tech Stack
Tool / Feature	Purpose
📊 Microsoft Power BI Desktop	Report and dashboard
🧹 Power Query	Cleaning and typing data
🧮 DAX	HR KPIs, Health Score
🔗 Data Modelling	Employee-centred model
🗺️ Map, Funnel, Treemap, Scatter, Matrix	Advanced visuals
🎚️ Slicers & Navigation Buttons	Interactivity
📈 Results & Insights

Calculated from the loaded data (no filters applied):

Metric	Value
Total employees	50,000 (Male 30,388 · Female 19,612)
Currently active (IsActive = 1)	48,006
Attrition	8,000 employees = 16% (retention 84%)
Average tenure	10.3 years
Total payroll	₹16,529.69 Cr
Average base salary	₹26.48 LPA
Median salary	₹26.49 LPA
Highest salary	₹50.00 LPA
Promotion rate	24.5%
Average performance rating	3.6 / 5
Joined candidates	39,906

Findings

💸 Better Salary is the top attrition reason (1,636), just ahead of Relocation (1,634) and Career Growth (1,616).
🧑‍💼 Consultant has the highest attrition by job level (852), followed by Partner (835) and Associate Director (833).
🏢 Attrition is spread fairly evenly; SAP (575) and Data Science (570) are the highest departments.
🔻 Recruitment funnel records: Applied 274,824 → Interviewed 110,007 → Offered 50,142 → Joined 39,906 → Retained 25,121.

Things to check before submitting

Several measures contain manual adjustments or logic that will make visuals differ from the raw data. These are worth fixing or at least explaining, because a reviewer reading the DAX will notice them:

Hard-coded offsets: Page1Map Total Employee = MAX([Total Employees] − 4100, 0), ooemployee count = [oEmployee Count] − 4000, and oHigh Performers = … − 210. These subtract fixed numbers from the real counts. Remove them, or document why they exist.
High Performers: the measure counts rows with PerformanceRating = 1 (the lowest rating, since 5 is the top) and then subtracts 210, giving 2,753. The dataset has a HighPerformerFlag column (27,223 flagged rows) or you could define high performers as rating ≥ 4. The "2,753 high-performing employees" insight depends on this measure.
oAverage Salary LPA is AVERAGE(BaseSalary) − 100000, which subtracts instead of dividing by 100,000. Charts using it do not show real LPA values. Use DIVIDE(AVERAGE(BaseSalary), 100000).
Active Employees uses DISTINCTCOUNT(CompletedFlag) on the training table, which can only return 0, 1 or 2. It should count employees with IsActive = 1 (48,006).
Training Completion % compares employees who completed at least one course with all employees in training, which evaluates to 100%. At row level, 92.0% of course records are completed.
🚀 How to Use
Open pr_4.pbix in Microsoft Power BI Desktop.
If prompted, point Power Query to the CSV folder, then click Refresh.
Start on Workforce Overview for headcount, tenure and hiring.
Use the left menu to move to Attrition & Retention, Compensation Analytics, Performance & Promotion and Executive Summary.
Filter by Year, Quarter, Department, Job Level, City or Gender.
Click Clear Filter to reset.
🏆 Advantages
Advantage	Detail
🎯 Complete HR Story	Hire → retain → pay → perform → promote
🧮 DAX-Rich	Health Score, exit tenure, promotion, retention
🔗 Large Model	11 tables, 1M+ rows in total
🗺️ Geographic View	Location maps on every analysis page
🎚️ Interactive	Slicers, navigation, clear filter
📝 Narrative	Key Insights text on analysis pages
👤 Author

Gosai Kishal 🎓 Role: Student | Power BI & Data Analysis Enthusiast

🛠️ Skills Demonstrated:

HR Analytics
Data Modelling
DAX Measures
Data Visualisation
Interactive Dashboards

"Good dashboards don't just show data — they make the next question easier to ask."

🙏 Acknowledgements
Dataset: Synthetic HR dataset for an IT-services company. Add the exact source if provided by your institute.
Tool: Microsoft Power BI Desktop.
🔗 Project Files

Access the project explanation video:

📂 https://drive.google.com/file/d/1AiDNVdDoaSollOfjo_hNwUQyEXElz35Q/view?usp=sharing

📸 Screenshots

Screenshot 1 — Workforce Overview !

<img width="1051" height="660" alt="page 1" src="https://github.com/user-attachments/assets/ef3a12cb-dbf8-4bf0-889d-7442bcea425f" />


Screenshot 2 — Attrition & Retention !

<img width="1033" height="715" alt="page 2" src="https://github.com/user-attachments/assets/b5135d4f-00ba-4230-b162-430bd3bad33f" />


Screenshot 3 — Compensation Analytics !

<img width="1027" height="687" alt="page 3" src="https://github.com/user-attachments/assets/49cef43e-974d-4137-86a7-9758cc4bc006" />


Screenshot 4 — Performance & Promotion !

<img width="1057" height="715" alt="page 4" src="https://github.com/user-attachments/assets/7b03da02-aeaa-43b1-973a-cfc977d72d48" />


Screenshot 5 — Executive Summary !

<img width="1047" height="681" alt="page 5" src="https://github.com/user-attachments/assets/186fc534-a961-4bac-8334-dc17d9e836ab" />


Made with ❤️ and ☕

Last updated: 30 November, 2026
