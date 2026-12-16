# HR Analytics Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Excel](https://img.shields.io/badge/Excel-Dataset-green)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## Project Overview

The HR Analytics Dashboard is an interactive Business Intelligence project developed using Microsoft Power BI to analyze employee information and HR operations.

The dashboard provides insights into workforce distribution, recruitment performance, employee attrition, attendance, and performance indicators.

The main objective is to help HR teams monitor workforce trends, identify employee-related challenges, and support management decision-making through data-driven insights.

## Project Objectives

- Analyze employee demographics and workforce distribution.
- Monitor employee hiring trends and recruitment performance.
- Identify employee attrition patterns and retention trends.
- Analyze employee attendance and leave information.
- Evaluate employee performance across departments.
- Provide interactive dashboards for HR reporting.
- Support workforce planning and management decisions.

## Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and measures |
| Microsoft Excel | Dataset preparation |
| Data Modelling | Establishing table relationships |

## Dashboard Modules

### 1. Executive HR Overview

Provides an overall view of employee demographics and workforce distribution.

**Key Metrics:**
- Total Employees
- Active Employees
- New Joiners
- Exit Count
- Attrition Rate
- Average Employee Age
- Gender Distribution

**Visualizations:**
- Employee Distribution by Department
- Employee Distribution by Location
- Gender Composition
- Age Group Analysis
- Annual Hiring Trend
- Employment Type Distribution

### 2. Recruitment Analytics

Analyzes recruitment activities and hiring performance.

**Key Metrics:**
- Total Open Positions
- Candidates Interviewed
- Candidates Selected
- Positions Filled
- Offer Acceptance Rate
- Time to Hire

**Visualizations:**
- Monthly Hiring Trend
- Hiring by Department
- Recruitment Funnel
- Source of Hire Analysis
- Recruitment Status by Location
- Offer Acceptance Status

### 3. Attrition & Retention Analysis

Provides insights into employee exits and retention patterns.

**Key Metrics:**
- Total Attrition
- Attrition Rate
- Voluntary Attrition
- Involuntary Attrition
- Retention Rate

**Visualizations:**
- Attrition by Department
- Attrition by Location
- Attrition by Experience Level
- Attrition by Age Group
- Monthly Attrition Trend
- Attrition Reasons Analysis
- Voluntary vs Involuntary Attrition

### 4. Attendance & Performance Insights

Analyzes employee attendance, leave patterns, and performance indicators.

**Key Metrics:**
- Average Attendance Percentage
- Average Performance Rating
- Total Leave Days
- High Performers Count

**Visualizations:**
- Attendance by Department
- Attendance Trend
- Leave Analysis
- Performance Rating Distribution
- Performance vs Attendance Correlation
- Top and Bottom Performing Departments

## Dataset Description

The project uses a sample HR dataset covering the following categories:

**Employee Information**
- Employee ID
- Employee Name
- Gender
- Age
- Department
- Designation
- Employment Type
- Location
- Date of Joining
- Employee Status
- Exit Date
- Salary
- Performance Rating

**Recruitment Information**
- Requisition ID
- Candidate ID
- Interview Date
- Recruitment Stage
- Offer Released Date
- Offer Acceptance Status
- Joining Status
- Source of Hire

**Attendance Information**
- Employee ID
- Working Days
- Present Days
- Leave Days
- Attendance Percentage
- Work Mode

**Attrition Information**
- Attrition Type
- Attrition Reason
- Exit Interview Rating

*Note: This is sample project data. Confirm the actual record count and fields against the uploaded dataset.*

## Data Modelling

The project follows a recommended Star Schema approach to organize employee information and HR-related transactions.

**Dimension Tables**
- DimEmployee
- DimDate
- DimDepartment
- DimLocation

**Fact Tables**
- FactRecruitment
- FactAttendance
- FactAttrition
- FactPerformance

A dedicated Date Dimension supports historical reporting and time-based analysis.

Refer to the Data Model Diagram in the Documentation folder for the implemented relationships.

## DAX Measures

DAX is used to calculate HR metrics and KPIs.

Important measures include:

- Total Employees
- Active Employees
- New Joiners
- Exit Count
- Attrition Rate
- Retention Rate
- Open Positions
- Candidates Interviewed
- Candidates Selected
- Offer Acceptance Rate
- Attendance Percentage
- Average Performance Rating
- Monthly Hiring Count
- Monthly Attrition Count
- Year-to-Date Metrics

Detailed formulas and explanations are available in the Documentation folder.

## Interactive Features

- Department-wise filtering
- Location-based filtering
- Gender-based filtering
- Date and year slicers
- Employment type filtering
- Interactive charts and visuals
- Cross-filtering between dashboard visuals
- Dashboard page navigation

## Repository Structure

```text
HR-Analytics-Dashboard-PowerBI/
│
├── Dataset/
│   └── HR_Dataset.xlsx
│
├── PowerBI/
│   └── HR_Analytics_Dashboard.pbix
│
├── Screenshots/
│   ├── HR_Overview.png
│   ├── Recruitment_Analytics.png
│   ├── Attrition_Retention.png
│   └── Attendance_Performance.png
│
├── Documentation/
│   ├── HR_Analytics_Project_Documentation.pdf
│   ├── HR_Analytics_DAX_Measures_Documentation.pdf
│   └── HR_Data_Model.png
│
└── README.md
```

## Project Screenshots

### Executive HR Overview
![HR Overview](Screenshots/HR_Overview.png)

### Recruitment Analytics
![Recruitment Analytics](Screenshots/Recruitment_Analytics.png)

### Attrition & Retention
![Attrition and Retention](Screenshots/Attrition_Retention.png)

### Attendance & Performance
![Attendance and Performance](Screenshots/Attendance_Performance.png)

## Business Benefits

- Provides centralized HR reporting.
- Improves workforce visibility.
- Helps monitor recruitment performance.
- Identifies employee attrition patterns.
- Supports attendance monitoring.
- Provides employee performance insights.
- Supports data-driven workforce planning.

## Future Enhancements

- Predictive employee attrition analysis.
- Automated HR reporting.
- Real-time HR data integration.
- Advanced workforce forecasting.
- Employee-level drill-through reports.

## How to Use This Project

1. Clone or download this repository.
2. Download and install Microsoft Power BI Desktop.
3. Open the `.pbix` file from the PowerBI folder.
4. If required, update the dataset source path.
5. Refresh the data.
6. Explore the four interactive dashboard pages.

## Author

**Shyam Sundhar Gupta**

Project: HR Analytics Dashboard Using Power BI

Domain: Data Analytics & Business Intelligence

---

If you find this project useful, feel free to explore the dashboards and documentation.

**Thank you for visiting my project!**
