# Introduction
📊 Dive into the data job market! Focusing on data analyst roles, this project explores 💰 top-paying jobs, 🔥 in-demand skills, and 📈 where high demand meets high salary in data analytics.

🔎 SQL queries? Check them out here: [project_sql](/project_sql/)


# Background
### The questions I wanted to answer throight my project 
1. What are the top-paying data analyst jobs?
2. What skills are requeried for these top-paying jobs?
3. What skills are most in demand for data analyst?
4. Which skills are associated with higher salaries?
5. What are the most optimal skills to learn?


# Tools I Used
For my deep dive into the data analyst job market, I harnessed the power of several key tools: 

- **SQL**: The backbone of my analysis, allowing me to query the database and unearth critical insights. 
- **PostgreSQL**: The chosen database management system, ideal for handling the job posting data. 
- **Visual Studio Code**: My go-to for database management and executing SQL queries.
- **Git & Github**: Essential for version control and sharing my SQL scripts and analysis, ensuring collaboration and project tracking.


# The Analysis
Each query for this project aimed at investigating specific aspects of the data analyst job marke.

Here's how I approached each question:

### 1.  What are the top-paying data analyst jobs?
``` sql
SELECT
    job_id,
    job_title,
    job_location,
    job_schedule_type,
    salary_year_avg,
    job_posted_date,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN
    company_dim ON job_postings_fact.company_id = company_dim.company_id    
WHERE
    job_title_short = 'Data Analyst'
    AND job_location = 'Anywhere'
    AND salary_year_avg IS NOT NULL
ORDER BY
    salary_year_avg DESC
LIMIT 
    10;
```
![Top Paying Roles](Images/Query_1.png)

*Across the sample of high-paying remote and hybrid data positions, annual compensation spans from $184,000 USD to $650,000 USD, yielding a mean salary of $264,506 USD and a median of $211,000 USD. Mantys represents a prominent outlier by offering $650,000 USD for a Data Analyst role, nearly double the second-highest salary of $336,500 USD for a Director of Analytics position at Meta. Executive and senior titles like Director and Principal Analyst consistently occupy the upper tier, while specialized analyst roles establish a strong lower baseline above $180,000 USD.*

### 2. What skills are requeried for these top-paying jobs?

```sql
WITH top_paying_jobs AS (
    SELECT
        job_id,
        job_title,
        salary_year_avg,
        name AS company_name
    FROM
        job_postings_fact
    LEFT JOIN
        company_dim ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        job_title_short = 'Data Analyst'
        AND job_location = 'Anywhere'
        AND salary_year_avg IS NOT NULL
    ORDER BY
        salary_year_avg DESC
    LIMIT 10
)

SELECT 
    top_paying_jobs.*,
    skills
FROM
    top_paying_jobs
INNER JOIN 
    skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN
    skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id 
ORDER BY
    top_paying_jobs.salary_year_avg DESC;
```
![Top Paying Roles](Images/Query_2.png)
*Among the top-paying data analyst job postings evaluated, SQL emerges as the single most critical requirement, appearing in 100% of the roles (8 out of 8 listings), closely followed by Python (7 listings) and Tableau (6 listings). Data manipulation libraries like Pandas and statistical tools like R demonstrate solid demand alongside cloud warehousing solutions such as Snowflake and Azure. While traditional software like Excel maintains a presence in top-tier positions, high-compensation roles heavily prioritize core database querying, programming, and executive visualization tools.*



### 3. What skills are most in demand for data analyst?
```sql
SELECT
    skills,
    COUNT(SKILLS_JOB_DIM.job_id) AS demand_count
FROM
    job_postings_fact
INNER JOIN 
    skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN
    skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id 
WHERE
    job_title_short = 'Data Analyst'
GROUP BY
    skills
ORDER BY
    demand_count DESC
LIMIT 10;
```

![Top Paying Roles](Images/Query_3.png)
*Across overall data analyst job postings, SQL stands as the undisputed foundational skill with 92,628 mentions—appearing in significantly more listings than any other technology. Excel (67,031) and Python (57,326) round out the top three, together accounting for over 54% of the total skill demand across the dataset. Business intelligence tools also showcase high industry adoption, led by Tableau (46,554) and Power BI (39,468), while general productivity software like PowerPoint, Word, and SAP register lower relative demand, underscoring a clear market preference for data querying, scripting, and visual analytics capabilities.*




### 4. Which skills are associated with higher salaries?
```sql
SELECT
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM
    job_postings_fact
INNER JOIN 
    skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN
    skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id 
WHERE
    job_title_short = 'Data Analyst'
    AND salary_year_avg IS NOT NULL
GROUP BY
    skills
ORDER BY
    avg_salary DESC
LIMIT 10;
```
![Top Paying Roles](Images/Query_4.png)
*Among the highest-paying skills for data analysts, SVN leads as a distinct outlier with an average annual salary of $400,000 USD, likely driven by specialized legacy system maintenance requirements. Blockchain and smart contract technology via Solidity commands the second-highest average compensation at $179,000 USD, followed by specialized database, automated machine learning, and backend infrastructure tools like Couchbase ($160,515 USD), DataRobot ($155,486 USD), and Golang ($155,000 USD). Overall, the top 10 highest-paying skills average $177,937 USD per year, demonstrating that niche technical proficiencies in DevOps, cloud infrastructure (Terraform, VMware), specialized R packages (dplyr), and enterprise communications (Twilio) command premium market rates above standard analyst baselines.*



### 5. What are the most optimal skills to learn?
```sql
WITH skills_demand AS (
    SELECT
        skills_job_dim.skill_id,
        skills_dim.skills,
        COUNT(skills_job_dim.job_id) AS demand_count
    FROM
        job_postings_fact
    INNER JOIN 
        skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN
        skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id 
    WHERE
        job_title_short = 'Data Analyst'
        AND salary_year_avg IS NOT NULL
        AND job_work_from_home = TRUE
    GROUP BY
        skills_job_dim.skill_id,
        skills_dim.skills
),

average_salary AS (
    SELECT
        skills_job_dim.skill_id,
        ROUND(AVG(job_postings_fact.salary_year_avg), 0) AS avg_salary
    FROM
        job_postings_fact
    INNER JOIN 
        skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN
        skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id 
    WHERE
        job_title_short = 'Data Analyst'
        AND salary_year_avg IS NOT NULL
        AND job_work_from_home = TRUE
    GROUP BY
        skills_job_dim.skill_id
)


SELECT 
    skills_demand.skill_id,
    skills_demand.skills,
    demand_count,
    avg_salary
FROM
    skills_demand
INNER JOIN
    average_salary ON skills_demand.skill_id = average_salary.skill_id
WHERE
    demand_count > 10
ORDER BY
     avg_salary DESC,
    demand_count DESC
```
![Top Paying Roles](Images/Query_5.png)
c*Analyzing the intersection of job posting volume and compensation reveals two distinct skill profiles in the data analytics market. High-volume foundational skills—led by SQL (398 postings, $97,237 average salary), Excel (256 postings, $87,288), and Tableau (230 postings, $99,288)—form the baseline requirement for most roles, securing broad market liquidity. Conversely, high-paying cloud, software engineering, and data platform technologies command the top salary tier despite lower total posting volumes, highlighted by Go ($115,320 average salary, 27 postings), Snowflake ($112,948, 37 postings), Azure ($111,225, 34 postings), and AWS ($108,317, 32 postings). Python ($101,397, 236 postings) and R ($100,499, 148 postings) hit the sweet spot of optimal skills, delivering both extensive job availability and consistent six-figure compensation.*