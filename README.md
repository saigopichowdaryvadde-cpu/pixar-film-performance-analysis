# 🎬 Pixar Film Performance Analysis

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Data Visualization](https://img.shields.io/badge/Data_Visualization-6E40C9?style=flat-square)
![Statistics](https://img.shields.io/badge/Statistical_Analysis-555555?style=flat-square)

**University of Houston · M.S. Management Information Systems**

A business-intelligence project analyzing Pixar films from both a **financial** and an **audience/critic** perspective to answer one question:

> **Do bigger production budgets lead to stronger box office, profitability and ratings?**

## 🎯 Business Problem

Studios invest heavily in production. This analysis compares production budget, worldwide revenue, estimated profit and ROI against IMDb, Rotten Tomatoes and Metacritic ratings to understand **investment efficiency** across Pixar's catalog.

## 🏗️ Workflow

```mermaid
flowchart TD
    A[Pixar movie dataset<br/>budget · revenue · details · ratings] --> B[Data cleaning & validation<br/>missing values · formats · consistency]
    B --> C[Power BI data model + DAX measures<br/>financial KPIs]
    C --> D[Financial performance dashboard]
    C --> E[Audience & critic ratings dashboard]
    D --> F[Business insights<br/>investment efficiency]
    E --> F
```

## 📐 Key DAX Measures

```dax
Total Revenue      = SUM ( Movies[Revenue] )
Total Budget       = SUM ( Movies[Budget] )
Total Profit       = [Total Revenue] - [Total Budget]
ROI %              = DIVIDE ( [Total Profit], [Total Budget], 0 ) * 100
Average IMDb Rating = AVERAGE ( Movies[IMDb] )
```

> *Profit is a simplified estimate (box office minus production budget). Marketing, distribution and revenue-sharing costs are not included.*

## 📊 Dashboards

| Dashboard | What it shows |
|-----------|---------------|
| 💰 **Financial performance** | Revenue trends, production budget, estimated profit, ROI, budget vs. revenue comparisons |
| ⭐ **Audience & critic performance** | IMDb, Rotten Tomatoes and Metacritic ratings, movie-by-movie comparisons, audience vs. critic views |

## 🔍 Key Insights

- A **higher production budget did not consistently mean higher profit or better ratings**; some lower-budget films performed very well.
- Comparing rating platforms reveals where **audience and critic perceptions differ**.
- ROI is a more useful lens than raw revenue for judging investment efficiency.

## 🧠 Skills Demonstrated

Data cleaning & validation · Power BI data modeling · DAX measures · KPI design · dashboard storytelling · financial analysis

---

👤 **Sai Gopichand Vadde** · Data Engineer · [LinkedIn](https://www.linkedin.com/in/saigopichandvadde/)
