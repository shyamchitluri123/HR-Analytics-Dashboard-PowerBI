# HR Analytics Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Excel](https://img.shields.io/badge/Excel-Dataset-green)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Project](https://img.shields.io/badge/Project-HR%20Analytics-brightgreen)

## 1. Project Overview

The HR Analytics Dashboard is an interactive Business Intelligence project developed using Microsoft Power BI to analyze employee information and HR operations.

The dashboard provides meaningful insights into workforce distribution, recruitment performance, employee attrition, attendance, and performance indicators.

The primary objective is to help HR teams monitor workforce trends, identify employee-related challenges, and support management decision-making through data-driven insights.

The project consists of four interactive dashboards covering different aspects of Human Resource Management.

## 2. Project Objectives

- Analyze employee demographics and workforce distribution.
- Monitor employee hiring trends and recruitment performance.
- Identify employee attrition patterns and retention trends.
- Analyze employee attendance and leave information.
- Evaluate employee performance across departments.
- Provide interactive dashboards for HR reporting.
- Support workforce planning and management decisions.

## 3. Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and measures |
| Microsoft Excel | Dataset preparation |
| Data Modelling | Establishing table relationships |

## 4. Dashboard Modules

### 4.1 Executive HR Overview

**Objective:** Provide an overall view of employee demographics and workforce distribution.

**Key Performance Indicators:**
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

**Business Purpose:**

Helps HR managers understand workforce composition, employee distribution, demographic patterns, and hiring trends.

### 4.2 Recruitment Analytics

**Objective:** Analyze recruitment activities and monitor hiring performance.

**Key Performance Indicators:**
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
- Offer Acceptance Status by Department

**Business Purpose:**

Helps identify recruitment trends, monitor candidate progression, understand recruitment sources, and evaluate hiring effectiveness.

### 4.3 Attrition & Retention Analysis

**Objective:** Understand employee exits and identify attrition patterns.

**Key Performance Indicators:**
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

**Business Purpose:**

Helps HR teams identify departments with higher employee exits, understand attrition patterns, and recognize potential employee retention challenges.

### 4.4 Attendance & Performance Insights

**Objective:** Analyze employee attendance, leave patterns, and performance indicators.

**Key Performance Indicators:**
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

**Business Purpose:**

Helps management understand employee attendance patterns, analyze leave utilization, and evaluate employee performance across departments.

## 5. Dataset Description

The project uses a sample HR dataset containing employee and HR-related information.

The dataset covers the following categories:

### Employee Information
- Employee ID
- Employee Name
- Gender
- Age
- Age Group
- Department
- Designation
- Manager
- Employment Type
- Location
- Date of Joining
- Employee Status
- Exit Date
- Experience Level
- Salary
- Performance Rating

### Recruitment Information
- Requisition ID
- Open Position
- Candidate ID
- Interview Date
- Recruitment Stage
- Offer Released Date
- Offer Accepted
- Joining Status
- Source of Hire

### Attendance Information
- Employee ID
- Working Days
- Present Days
- Leave Days
- Attendance Percentage
- Work Mode

### Attrition Information
- Attrition Type
- Attrition Reason
- Exit Interview Rating

**Note:** This project uses sample data for demonstration and analytical purposes.

## 6. Data Cleaning & Transformation

Data preparation was performed using Power Query in Power BI.

The major activities include:

1. Imported the HR dataset into Power BI.
2. Checked and corrected column data types.
3. Removed duplicate records wherever appropriate.
4. Handled missing and null values.
5. Standardized department and location names.
6. Created age groups for demographic analysis.
7. Prepared date-related columns for historical analysis.
8. Validated employee status and exit information.
9. Checked numerical fields such as salary, working days, and attendance.

## 7. Data Modelling

The project uses a structured data modelling approach to organize employee information and HR-related transactions.

A Star Schema is the recommended modelling approach.

**Dimension Tables:**
- DimEmployee
- DimDate
- DimDepartment
- DimLocation

**Fact Tables:**
- FactRecruitment
- FactAttendance
- FactAttrition
- FactPerformance

A dedicated Date Dimension supports historical reporting, monthly analysis, and Year-to-Date calculations.

The actual table structure and relationships are documented in the Data Model Diagram.

## 8. DAX Measures

DAX (Data Analysis Expressions) was used to create calculated measures and KPIs for the HR dashboards.

Important measures include:

### Employee Metrics
- Total Employees
- Active Employees
- New Joiners
- Exit Count
- Average Employee Age

### Recruitment Metrics
- Open Positions
- Candidates Interviewed
- Candidates Selected
- Positions Filled
- Offer Acceptance Rate
- Average Time to Hire

### Attrition Metrics
- Attrition Rate
- Retention Rate
- Voluntary Attrition
- Involuntary Attrition
- Monthly Attrition Count

### Attendance & Performance Metrics
- Attendance Percentage
- Total Leave Days
- Average Performance Rating
- High Performers Count

### Time Intelligence
- Monthly Hiring Count
- Monthly Attrition Count
- Year-to-Date Hiring
- Year-to-Date Attrition

Detailed formulas and calculation explanations are available in the Documentation folder.

## 9. Interactive Features

The dashboard includes interactive features to improve the user experience.

- Department-wise slicers
- Location-based filters
- Gender-based filters
- Date and year slicers
- Employment type filters
- Interactive charts and visuals
- Cross-filtering between visuals
- Dashboard page navigation

These features allow users to analyze HR information from different perspectives.

## 10. Business Benefits

- Provides centralized HR reporting.
- Improves workforce visibility.
- Helps monitor recruitment performance.
- Identifies employee attrition patterns.
- Supports attendance monitoring.
- Provides employee performance insights.
- Reduces manual reporting efforts.
- Supports data-driven workforce planning.

## 11. Project Screenshots

### 11.1 Executive HR Overview

![HR Overview](Dashboards/Screenshots/HR_Overview.png)

### 11.2 Recruitment Analytics

![Recruitment Analytics](Dashboards/Screenshots/Recruitment_Analytics.png)

### 11.3 Attrition & Retention Analysis

![Attrition and Retention](Dashboards/Screenshots/Attrition_Retention.png)

### 11.4 Attendance & Performance Insights

![Attendance and Performance](Dashboards/Screenshots/Attendance_Performance.png)

## 12. Repository Structure

```text
HR-Analytics-Dashboard-PowerBI/
│
├── Dataset/
│   └── HR_Dataset.xlsx
│
├── PowerBI/
│   └── HR_Analytics_Dashboard.pbix
│
├── Dashboards/
│   └── Screenshots/
│       ├── HR_Overview.png
│       ├── Recruitment_Analytics.png
│       ├── Attrition_Retention.png
│       └── Attendance_Performance.png
│
├── Documentation/
│   ├── HR_Analytics_Project_Documentation.pdf
│   ├── HR_Analytics_DAX_Measures_Documentation.pdf
│   └── HR_Data_Model.png
│
└── README.md
```

## 13. How to Use This Project

1. Clone or download this GitHub repository.
2. Install Microsoft Power BI Desktop.
3. Open the Power BI file from the PowerBI folder.
4. If required, update the dataset source path.
5. Refresh the data.
6. Explore all four interactive dashboard pages.

## 14. Future Enhancements

- Predictive employee attrition analysis.
- Automated HR reporting.
- Real-time HR data integration.
- Advanced workforce forecasting.
- Employee-level drill-through reports.
- Integration with HR management systems.

## 15. Project Deliverables

The project repository contains the following deliverables:

1. Power BI Dashboard (.pbix)
2. Sample HR Dataset (.xlsx / .csv)
3. Project Documentation (.pdf)
4. DAX Measures Documentation (.pdf)
5. Data Model Diagram (.png)
6. Dashboard Screenshots (.png)

## 16. Conclusion

The HR Analytics Dashboard demonstrates how Microsoft Power BI can transform raw HR data into meaningful business insights.

By combining employee information, recruitment metrics, attrition analysis, attendance records, and performance indicators, the project provides a centralized reporting solution for HR management.

The dashboard supports workforce analysis, recruitment monitoring, employee retention analysis, and performance evaluation.

This project demonstrates practical skills in data cleaning, Power Query, DAX, data modelling, KPI development, and interactive dashboard creation.

## 17. Author

**Shyam Sundhar Gupta**

**Project:** HR Analytics Dashboard Using Power BI

**Domain:** Data Analytics & Business Intelligence

**Technologies:** Power BI | DAX | Power Query | Excel

---

If you find this project useful, feel free to explore the dashboards and documentation.

**Thank you for visiting my project!**
