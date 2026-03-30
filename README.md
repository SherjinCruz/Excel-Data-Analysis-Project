# 📊 Data Science Job Market & Salary Analysis

## 🎯 Project Overview
As a former job seeker, I was struck by the lack of concrete data regarding the most optimal skills and salary benchmarks in the data science market. This project serves as a comprehensive guide for data professionals, utilizing real-world 2023 job posting data to uncover how skills, job titles, and locations impact earning potential.

## 🔍 Questions Analyzed

1. **Skill Depth vs. Pay:** Do more skills result in higher compensation?
2. **Geographic Trends:** How do salaries vary across different global regions?
3. **Market Demand:** Which skills are most requested by top employers?
4. **High-Value Skills:** Which specific technical competencies command the highest pay?

## 🛠️ Technical Toolkit
To process and visualize this data, I utilized advanced Excel features:

- **Power Query:** For ETL (Extract, Transform, Load) processes.
- **Power Pivot & DAX:** To create a relational data model and complex measures.
- **Advanced Charting:** Including Combo Charts, Map Charts, and Dynamic Bar Charts.
- **Dashboard Features:** Data Validation, Dynamic Arrays, and Filter Functions.

## 1️⃣ Deep Dive: Skill & Salary Analysis

## Data Preparation (ETL)
Using Power Query, I extracted data from **data_salary_all.xlsx** to create two distinct tables:
- **data_jobs_all:** Primary job information (titles, salaries, locations).
- **data_job_skills:** A granular breakdown of skills associated with each Job ID.
- **Transformation steps included:** Cleaning text, trimming whitespace, and optimizing column types for analysis.

## Key Insights

- **The "Skill Premium":** There is a strong positive correlation between the number of skills requested and the median salary.Specialized roles like Senior Data Engineer command higher value through complex skill requirements compared to more general roles like Business Analyst.
- **The US Tech Bubble:** US-based roles show a significant salary premium over international roles, particularly in high-tech specializations.
- **The "Big Three": SQL, Python, and Excel** remain the most requested skills, but cloud technologies (AWS/Azure) are rapidly becoming essential for top-tier salaries.

## 2️⃣ Interactive Salary Dashboard
The final phase of this project was the creation of a dynamic Excel Salary Dashboard designed to help job seekers negotiate better offers.

## 📉 Dashboard Features

- **Median Salary Bar Chart:** Automatically sorts job titles to identify high-paying roles at a glance.
- **Global Salary Map:** A geographic visualization highlighting regional pay disparities.
- **Dynamic Filtering:** Users can filter by Job Title, Country, and Schedule Type (Full-time, Contract, etc.) using Data Validation lists.

# 🧮 Custom DAX & Formulas

To power the dashboard, I developed custom logic to handle complex filtering:

**Median Salary Calculation:**

```excel

=MEDIAN(
  IF(
    (jobs[job_title_short]=A2)*
    (jobs[job_country]=country)*
    (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
    (jobs[salary_year_avg]<>0),
    jobs[salary_year_avg]
  )
)
```

## Dynamic Schedule Type List:
Used to clean the UI by removing messy string data (like "and" or commas) from the filter dropdowns:

```Excel
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
```

## 🏁 Conclusion
This analysis confirms that the data science market rewards specialization. Investing time in high-value skills like Python and SQL—and moving toward Cloud and Engineering roles—is the most effective way to maximize salary growth. This dashboard provides the transparency needed for professionals to align their career paths with current market standards.

## 📂 Project Files

- **Dashboard:** [1_Salary_Dashboard](/Project_1-Dashboard/1_Salary_Dashboard.xlsx)
- **Analysis Report:** [Project_2_Analysis](/Project_2-Analysis/1_Analysis.xlsx)