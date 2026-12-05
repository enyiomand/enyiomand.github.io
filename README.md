---
layout: default
title: Data Analytics Portfolio
permalink: /
---

# Data Analytics Portfolio

A selection of projects demonstrating my skills in data analysis, business intelligence, data modelling and operational performance analysis.

## Featured Projects

{% assign sorted_projects = site.projects | sort: "order" %}

{% for project in sorted_projects %}

## {{ project.title }}

**Tools:** {{ project.tools }}

{% if project.period %}
**Data Period:** {{ project.period }}
{% endif %}

{% if project.image %}
![{{ project.title }}]({{ project.image | relative_url }})
{% endif %}

{{ project.content | markdownify }}

{% if project.github_url %}
[View Full Project on GitHub →]({{ project.github_url }})
{% endif %}

---

{% endfor %}

## Technical Skills

| Category | Skills |
|---|---|
| Data Analysis | SQL, Excel, DAX |
| Data Visualisation | Power BI, Excel Dashboards |
| Data Preparation | Power Query, SSIS, ETL |
| Database Management | SQL Server, Relational Database Design |
| Data Modelling | Dimensional Modelling, Fact and Dimension Tables |
| Business Analytics | KPI Development, Performance Analysis, Operational Reporting |

## Education

**MSc Artificial Intelligence and Data Science**  
University of Hull, United Kingdom

**BTech Mathematics and Computer Science**  
Federal University of Technology, Owerri

## Contact

<!-- [GitHub](https://github.com/enyiomand) -->



<!-- # Data Analytics Project Portfolio

{% for project in site.projects %}
{{ project.content | markdownify }}

<hr>
{% endfor %} -->



<!-- # Data Analytics Project Portfolio

# Project 1

**Title:** A&E Activity and Four-Hour Performance Dashboard — England, August–September 2026

**Tools Used:** Microsoft Excel (Power Query Editor, structured tables, PivotTables, PivotCharts, formulas and slicers)

**Project Description:** I developed an interactive dashboard using NHS England provider-level A&E data for August and September 2026. I prepared the data in a provider-by-month table and used PivotTables and PivotCharts to compare attendance volumes, four-hour performance and admission waits across regions and providers. The month and region slicers allow users to explore different selections. Regional performance rates are calculated from summed attendance counts, rather than by averaging provider percentages.

**Key findings:**

- **Regional performance follows a consistent pattern:** London ranks highest and the South West lowest for both all-department and major A&E four-hour performance. This suggests that the regional differences are not limited to one department type.

- **Major A&E performance is lower in every region:** The gap between major A&E and all-department performance ranges from 12.3 to 14.9 percentage points. The widest gap is in the South West, indicating that the difference is not just a national average effect.

- **One provider stands out among the lowest performers:** University Hospitals Plymouth’s major A&E four-hour rate is 8.3 percentage points below the next-lowest provider shown. This flags a result for further investigation; the dashboard alone cannot explain its cause.

- **High activity and high wait counts overlap:** Four of the five providers with the highest attendance volumes also appear among the five with the most admission waits over 12 hours. These are absolute counts, so comparing wait rates against provider activity would be needed to assess relative burden.

**Dashboard Overview:** KPI cards summarize overall activity, four-hour performance and waits over 12 hours. Regional bar charts compare all-department and major A&E performance, while a doughnut chart shows the regional share of attendances. Provider charts highlight the highest attendance volumes, the lowest major A&E four-hour rates and the largest counts of admission waits over 12 hours. Month and region slicers let users filter the dashboard. The results describe the selected two-month period and are not adjusted for differences in provider size, service mix or patient complexity.

[A & E Dashboard File](AE-by-provider-B5lUR.xlsx)


![A & E Dashboard](a&e_dashboard.png)



# Project 2

**Title:** [Employee Workforce and Salary Analysis with SQL](./employee_db.sql)

**Tools Used:** Microsoft SQL Server, including joins, aggregate functions, filters, string and date functions, a CTE and window functions.

**Project Description:** This project uses Microsoft SQL Server to explore a relational HR dataset containing employee records and position details. I joined the tables by employee ID and wrote queries to answer practical workforce questions, including how employees are distributed across departments and gender groups, which employees hold managerial roles, and how salaries vary across the records. The queries use filtering, aggregation, sorting, string functions and ranking to make the data easier to examine and report which shows how SQL can help organise employee information and support routine HR analysis.

**Key findings:** Joining the employee and position tables by employee ID brings department, demographic, role and salary details into one view. The department and gender summaries, with the selected date-of-birth range, provide ways to examine how employees are represented across groups. The role and joining-date queries add context about job positions and employment records, while the salary filters and rankings help review both a chosen pay band and the extremes of the salary range. These queries show how the dataset can support a closer look at workforce structure and compensation. -->
