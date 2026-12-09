---
title: "Employee Workforce and Salary Analysis"
layout: project
order: 3
category: "Workforce Analytics"
tools: "Microsoft SQL Server, T-SQL"
summary: >-
  A relational HR data analysis project using SQL to investigate
  employee demographics, departmental distribution, organisational
  structure, employment patterns and salary differences.
# github_url: "https://github.com/enyiomand/employee-workforce-analysis"
---

### Project Overview

This project uses SQL Server to analyse a relational HR dataset containing employee demographics, departmental information, job positions and salary records.

I developed SQL queries to investigate workforce distribution, managerial roles, employment patterns and salary differences. Employee and position tables were joined using employee identifiers to provide an integrated view of workforce information.

The analysis demonstrates how SQL can support routine HR reporting, workforce planning and compensation analysis.

### Key Areas of Analysis

- **Workforce distribution:** Examined employee representation across departments, gender groups and selected date-of-birth ranges.

- **Organisational structure:** Identified employees holding managerial positions and examined the distribution of job roles.

- **Employment patterns:** Analysed employee joining dates and employment records.

- **Compensation analysis:** Examined salary distributions, selected salary bands and the highest and lowest salary records using filtering and ranking techniques.

### SQL Techniques Demonstrated

- Table joins and relational data retrieval.
- Aggregate functions and grouped analysis.
- Conditional filtering and sorting.
- String and date functions.
- Common Table Expressions (CTEs).
- Window functions and salary ranking.

### Business Applications

The analysis demonstrates how employee data can support workforce reporting, departmental planning, demographic analysis and compensation reviews.

[View SQL Scripts]({{ '/project-files/employee-workforce/employee_db.sql' | relative_url }})



<!-- ---
title: "Employee Workforce and Salary Analysis with SQL"
layout: default
---


# Project 2

**Title:** [Employee Workforce and Salary Analysis with SQL](/project-files/employee-workforce/employee_db.sql)


**Tools Used:** Microsoft SQL Server, including joins, aggregate functions, filters, string and date functions, a CTE and window functions.

**Project Description:** This project uses Microsoft SQL Server to explore a relational HR dataset containing employee records and position details. I joined the tables by employee ID and wrote queries to answer practical workforce questions, including how employees are distributed across departments and gender groups, which employees hold managerial roles, and how salaries vary across the records. The queries use filtering, aggregation, sorting, string functions and ranking to make the data easier to examine and report which shows how SQL can help organise employee information and support routine HR analysis.

**Key findings:** Joining the employee and position tables by employee ID brings department, demographic, role and salary details into one view. The department and gender summaries, with the selected date-of-birth range, provide ways to examine how employees are represented across groups. The role and joining-date queries add context about job positions and employment records, while the salary filters and rankings help review both a chosen pay band and the extremes of the salary range. These queries show how the dataset can support a closer look at workforce structure and compensation. -->
