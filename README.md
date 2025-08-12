# Online Course Analytics Dashboard

*An end-to-end Power BI project designed to analyze a comprehensive dataset of online courses. This dashboard provides actionable insights into course popularity, skill demand, viewership trends, and instructor performance to help an EdTech startup make data-driven business decisions.*

---

### **Dashboard Screenshot**

![Online Courses Analysis Dashboard](https://github.com/Sourabh1710/Online-Course-Analytics-Dashboard/blob/main/Online%20Courses%20Analysis%20Dashboard.png) 

---

### Table of Contents
* [Problem Statement](#problem-statement)
* [Dashboard Insights & Key Features](#dashboard-insights--key-features)
* [Tech Stack](#tech-stack)
* [Data Cleaning & Transformation (Power Query)](#data-cleaning--transformation-power-query)
* [How to Use This Project](#how-to-use-this-project)
* [Project Structure](#project-structure)

---

### Problem Statement

An emerging EdTech startup needs to understand the landscape of online education to position itself effectively in the market. The company has collected a diverse dataset of online courses from various platforms but lacks a clear way to extract meaningful insights. They need to understand which course categories are popular, what skills are in high demand, how course duration and the number of subtitles affect viewership, and who the top-performing instructors are.

The objective of this project is to build a dynamic and interactive Power BI dashboard that cleans, analyzes, and visualizes this data. The dashboard must be user-friendly and allow stakeholders to filter by course category, providing a tailored view of the data to formulate effective content, marketing, and business growth strategies.

---

### Dashboard Insights & Key Features
*   **Dynamic Category-wise Analysis:** A central slicer for **Course Category** drives all visuals on the dashboard, allowing for a focused analysis of specific domains like Data Science, Business, or Health.
*   **Course & Language Popularity:** Visuals clearly indicate that **Specializations** are the most common course type and **English** is the overwhelmingly dominant language for course delivery.
*   **In-Demand Skills Analysis (Word Cloud):** A dynamic word cloud highlights the most frequently mentioned skills in course descriptions. "Machine Learning," "Data Analysis," and "Python" are identified as top-demand skills. A key data transformation step was implemented to treat multi-word skills (e.g., "Data Science") as a single entity.
*   **Drill-Down Functionality:** The "Courses Per Language and Sub Category" chart allows users to drill down from a high-level category view to see the distribution of sub-categories and the languages they are offered in, revealing niche opportunities.
*   **Top 5 Category Analysis (DAX):** A matrix visual was created to display the language breakdown and average viewership for only the **Top 5 performing categories**. This was achieved using DAX measures with `RANKX` to rank categories by viewership and a conditional `IF` statement to filter the results dynamically.
*   **Correlation Analysis:** Line charts investigate the relationship between viewership and other factors, revealing that:
    *   Courses with a higher **number of subtitles** (specifically >15) tend to have higher average viewership.
    *   **Course duration** shows a potential positive correlation with viewership, suggesting users are willing to engage with longer, more in-depth content.
*   **Top Instructor Identification (Advanced Power Query):** The dashboard identifies top-rated instructors within each category. This required an advanced transformation in Power Query: splitting a single column containing multiple instructor names, **unpivoting** the data to create a normalized table structure, and then ranking instructors by their rating.

---

### Tech Stack

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-2E8B57?style=for-the-badge&logo=dax&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-00B050?style=for-the-badge&logo=power-query&logoColor=white)

---

### Data Cleaning & Transformation (Power Query)
Before visualization, the data underwent significant cleaning and transformation in Power Query to ensure accuracy and enable complex analysis:

*   **Error & Blank Handling:** Removed blank rows and rows containing errors to ensure data quality.
*   **Text Extraction & Cleaning:**
    *   Extracted numerical ratings (e.g., "4.9") from text strings (e.g., "4.9 stars") using the "Text Before Delimiter" function.
    *   Cleaned the `Skills` column by removing spaces between words to treat multi-word skills as a single entity for the word cloud (e.g., "Data Science" -> "DataScience").
*   **Custom Column Creation (M Language):**
    *   **Standardized Duration:** Created a custom column to convert all course durations (e.g., "3 Months", "30 minutes", "Flexible") into a uniform unit (Hours) using conditional logic.
    *   **Subtitle Count:** Created a column to count the number of available subtitles for each course by splitting the subtitle string by commas and counting the resulting list items.
*   **Advanced Data Shaping (Unpivoting):**
    *   To analyze individual instructors, the `Instructor` column (which often contained multiple comma-separated names) was split into multiple columns.
    *   These new columns were then **unpivoted** to transform the dataset from a wide format to a long, normalized format, with one row per instructor per course. This was critical for accurately rating and ranking individual instructors.

---

### How to Use This Project

Follow these steps to explore the dashboard on your local machine.

1.  **Software:** You must have **Power BI Desktop** installed.
2.  **Download Files:**
    *   Clone or download this repository to your local machine.
    *   The repository should contain the `.pbix` file and the data source (e.g., a `.csv` file in a `data` folder).
3.  **Open the Project:**
    *   Navigate to the project folder and double-click the `Online_Course_Dashboard.pbix` file to open it in Power BI Desktop.
4.  **Update Data Source (If Necessary):**
    *   If Power BI shows an error about a missing data source, go to `Transform data` -> `Data source settings`.
    *   Select the current source and click `Change Source...`.
    *   Browse to the location of the `.csv` data file on your machine and select it to re-establish the connection. Click `Apply Changes`.
5.  **Interact with the Dashboard:**
    *   Once loaded, you can fully interact with all the visuals, slicers, and drill-down features.

---

### Project Structure
```
    Online Course Analytics Dashboard/
    |
    ├── Online_Course_Dashboard.pbix # The main Power BI project file
    |
    │── Online_Courses.csv # The raw data source for the project
    |
    ├── Online Course Analytics Dashboard.png # Screenshot of the final dashboard
    └── README.md # This file
```

---

## 👤 Author
**Sourabh Sonker**                                                                                                                 
**Aspiring Data Scientist**
---
