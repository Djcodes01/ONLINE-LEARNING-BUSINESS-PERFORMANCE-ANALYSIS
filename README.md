# ONLINE-LEARNING-BUSINESS-PERFORMANCE-ANALYSIS
# 📊 Online Course Analytics – Business Performance & Student Engagement Dashboard

### An End-to-End Data Analytics Project | Excel • MySQL • Power BI

---

## 1. Project Overview & Purpose

The objective of this project is to analyse the business performance of an online learning platform by examining course sales, revenue generation, course categories, student enrolments and learning progress.

The project follows an end-to-end data analytics workflow, starting with raw data cleaning and validation in Excel, followed by structured SQL analysis in MySQL, and finally transforming analytical findings into an interactive Power BI dashboard.

The main purpose is to help understand how different courses and categories perform, identify revenue trends, evaluate student engagement and generate meaningful insights that can support business decision-making.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Excel  | Data cleaning, validation, transformation and preliminary analysis |
| MySQL | Data storage, querying and business analysis |
| Power BI | Data modelling, DAX calculations, KPI development and dashboard visualization |

**Technical Concepts Applied:**

- Excel: XLOOKUP, IF, SUMIFS, data validation and calculated columns.
- SQL: Joins, Subqueries, CTEs, GROUP BY, HAVING and Window Functions.
- Power BI: Data modelling, relationships, DAX measures, KPI cards, charts and slicers.

---

## 3. Data Sources & Dataset Description

The project uses four datasets representing different aspects of the online learning business.

### A. Courses Table
Contains course reference information:
- CourseID
- CourseName
- Category

### B. Course Sales Data
Contains course sales and performance information:
- CourseID
- SaleDate
- Price
- Sales
- Revenue
- CompletionRate

### C. Students Table
Contains student enrolment information:
- StudentID
- Student Name
- CourseName
- JoinDate

### D. Progress Table
Contains student learning progress:
- ProgressID
- StudentID
- CompletedLessons
- TotalLessons
- CompletionRatio

**Data Preparation:**

- Checked missing values and duplicate records.
- Standardized data types and date formats.
- Corrected category mismatches using the Courses Master table and XLOOKUP.
- Created calculated fields for revenue, price classification and analytical comparisons.
- Imported cleaned datasets into MySQL and subsequently Power BI.

---

## 4. Features & Project Highlights

### A. Business Problem

An online learning business needs to understand its course performance, revenue distribution and student engagement to identify opportunities for improvement.

However, raw sales and student datasets are difficult to interpret without proper cleaning, validation and analysis.

The project addresses this challenge by combining multiple datasets and analysing them through Excel, SQL and Power BI.

### B. Dashboard Goals

The Power BI dashboard was designed to:

1. Monitor overall sales and revenue performance.
2. Compare revenue contributions across course categories.
3. Identify high-performing courses.
4. Analyse monthly revenue trends.
5. Understand student enrolment and completion performance.
6. Provide an interactive view of important business KPIs.

### C. Key Visuals & Dashboard Components

- **KPI Cards:** Total Sales, Total Revenue, Total Courses and Average Completion Rate.
- **Revenue by Category:** Compare the financial contribution of Analytics, Tech and Productivity.
- **Monthly Revenue Analysis:** Understand revenue patterns over time.
- **Course Performance Analysis:** Compare individual course performance.
- **Student Analytics:** Examine enrolment and learning completion.
- **Interactive Filters:** Explore business performance through available slicers and filters.

### D. Business Impact & Key Insights

The analysis revealed several useful findings:

**1. Overall Revenue Performance**

Total revenue generated across the analysed sales data was ₹3,20,46,613.

**2. Category-Wise Revenue Contribution**

| Category | Total Revenue |
|---|---:|
| Analytics | ₹1,55,22,030 |
| Tech | ₹1,07,24,223 |
| Productivity | ₹58,00,360 |

Analytics was the highest revenue-contributing category.

**3. Sales Performance**

The dataset recorded 329,881 total sales units.

Excel Mastery recorded the highest sales volume, with 58,278 sales.

**4. Average Revenue per Sale**

Tech recorded the highest average revenue per sale at ₹99.5291, followed by Analytics at ₹97.9066 and Productivity at ₹94.8509.

**5. Data Quality Improvement**

During data validation, 198 category mismatches were identified and corrected by referring to the Courses Master table.

This helped improve the reliability of category-level analysis.

**6. Student Completion**

The Power BI dashboard reported an average completion rate of 67.43% from the cleaned sales dataset. This is distinct from the separate student progress analysis.

---

## 5. Project Workflow

The project was completed in three stages:

**Stage 1 – Excel**
- Data cleaning and preparation.
- Category validation and correction.
- Calculated fields and preliminary analysis.

**Stage 2 – MySQL**
- Database creation and data import.
- Relational data analysis using joins.
- Advanced queries using CTEs and window functions.
- Answering business questions.

**Stage 3 – Power BI**
- Data modelling and relationship creation.
- DAX measures and KPI development.
- Dashboard design and visualization.
- Business performance analysis.

---

## 6. Key Learnings

- Understanding the end-to-end data analytics lifecycle.
- Identifying and correcting data-quality issues.
- Working with relational datasets using SQL.
- Applying advanced SQL concepts to business questions.
- Creating data models and DAX measures in Power BI.
- Translating analytical results into business insights.
- Understanding how multiple analytics tools work together in a business environment.

---

## 7. Project Files & Repository Structure

The repository contains the project resources, organized by technology:

- Excel: Raw data, cleaned datasets and analysis workbook.
- SQL: Database setup, cleaning and business analysis queries.
- Power BI: Dashboard file and screenshots.
- Documentation: Project findings and supporting information.

---


Interested in using data analytics and AI to understand business problems and support data-driven decisions.
⭐ Thank you for exploring my project! Feedback and suggestions are always welcome.
---
### 8. screenshots / demos 
show what the dashboard looks like. - ![Alt text].(https://github.com/username/repo/assets/project_dashboard.png)
Example: ![Dashboard preview].(https://github.com/Djcodes01/ONLINE-LEARNING-BUSINESS-PERFORMANCE-ANALYSIS/blob/main/project_dashboard.png)


