# Data Jobs Dashboard with Power BI

![Main Dashboard](/images/main_page.gif)

## Introduction

This dashboard gives insights to **job seekers that are interested in the data job market**. The dashboard utilizes a **real-world dataset from 2023 to 2025** that was scraped from multiple job platforms, including the most popular platforms **LinkedIn and Indeed**. The dataset captures different metrics and variables for seeking a job, such as **yearly salaries, countries, locations, positions, and names of the companies**. This final version of the dashboard provides beneficial metrics and trends for those seeking opportunities in the data job market. 

## Skills Utilized

This project explored key Power BI features. Here's what we accomplished:

-   **⚙️ Data Transformation (ETL) with Power Query:** Cleaned, shaped, and prepped raw data for analysis—handling missing values, adjusting data types, and generating new columns.

-   **🧮 Implicit Measures:** Created calculations to surface essential insights and KPIs, such as `Median Yearly Salary` and `Job Count`.

-   **📊 Core Charts:** Applied **Column, Bar, Line, Scatter** and **Area Charts** to compare job volumes and monitor trends over time.

-   **🗺️ Geospatial Analysis:** Used **Map Charts** to show how jobs are distributed around the globe.

-   **🔢 KPI Indicators & Tables:** Displayed key metrics with **Cards** and offered detailed, sortable data through **Tables, Matrices**.

-   **🎨 Dashboard Design:** Built an intuitive, visually appealing layout, experimenting with both standard and less common chart types to effectively convey the data narrative.

-   **🖱️ Interactive Reporting:**
    -   **Slicers:** Enabled dynamic filtering of the report by Job Title.
    -   **Buttons & Bookmarks:** Designed smooth, click‑through navigation.
    -   **Drill-Through:** Allowed movement from a high‑level summary to a focused, detailed view.

## Dashboard Overview

### Main Page: High-Level Market View

![Main Page](/images/page_1.gif)

This is the main page of the dashboard project. It showcases key metrics for specific data job titles and the overall dataset by implementing KPIs, trend lines, scatter plots, bar charts, and matrix/tables. The median was used to exclude outliers and give users a better overview of the data job market.

### Drill Through Page: Specific Job Title Drill Through

![Drill Through Page](/images/page_2.gif)

This page deep dives into a selected job title. From the Main Page, users can drill through to this page for further analysis of that specific job. This page includes yearly and hourly salary ranges, geolocation with job count, work-from-home availability, whether a degree is mentioned in job postings, health insurance, top hiring platforms, and work schedule.

## Conclusion

This dashboard transforms real-world job market data into an interactive tool for data job seekers. By leveraging Power Query, key KPIs, core charts, geospatial analysis, and interactive features like drill-through and slicers, the dashboard delivers clear insights on salaries, job distribution, remote work, and hiring trends. The final product helps users understand market patterns and make informed career decisions.