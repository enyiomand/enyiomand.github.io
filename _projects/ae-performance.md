---
title: "A&E Activity and Four-Hour Performance Dashboard"
layout: project
order: 2
category: "Healthcare Analytics"
tools: "Microsoft Excel, Power Query, PivotTables, PivotCharts"
period: "August – September 2026"
image: "/assets/images/projects/ae-dashboard.png"
summary: >-
  An interactive Excel dashboard using NHS England provider-level data
  to examine A&E attendance volumes, four-hour performance, regional
  disparities and prolonged admission waits across healthcare providers.
# github_url: "https://github.com/enyiomand/nhs-ae-performance-analysis"
---

### Project Overview

I developed an interactive Excel dashboard using NHS England provider-level A&E data to evaluate attendance volumes, four-hour performance and admission waiting times across regions and healthcare providers.

Power Query was used to prepare and consolidate the monthly datasets, while PivotTables, PivotCharts and slicers supported interactive performance analysis.

Regional performance rates were calculated from aggregated attendance counts rather than averaging individual provider percentages, ensuring that differences in provider activity were appropriately reflected.

### Key Findings

- **Regional performance:** London recorded the highest four-hour performance and the South West the lowest across both all-department and major A&E services.

- **Major A&E performance:** Four-hour performance was lower in major A&E departments across every region, with gaps ranging from 12.3 to 14.9 percentage points.

- **Provider performance:** University Hospitals Plymouth recorded a major A&E four-hour performance rate 8.3 percentage points below the next-lowest provider displayed, highlighting an area for further investigation.

- **Activity and admission waits:** Four of the five providers with the highest attendance volumes also ranked among the five with the highest counts of admission waits exceeding 12 hours.

### Business Recommendations

The findings support further investigation into regional performance differences, major A&E capacity pressures and prolonged admission waits. Comparing waiting-time rates alongside attendance volumes would provide a more meaningful assessment of relative provider performance.

**Data Source:** NHS England A&E Attendances and Emergency Admissions statistics.

**Note:** The findings relate to the selected two-month reporting period and are not adjusted for differences in provider size, service mix or patient complexity.

[Download the Excel Dashboard]({{ '/project-files/ae-performance/AE-by-provider-B5lUR.xlsx' | relative_url }})





<!-- ---
title: "A&E Activity and Four-Hour Performance Dashboard"
layout: default
---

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

[Download the dashboard](/project-files/ae-performance/AE-by-provider-B5lUR.xlsx)

![A&E dashboard](/assets/images/projects/ae-dashboard.png) -->