# 🎬 MDb Movies Financial & Audience Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Financial_ROI-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-green?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-Ahmed_Mohamed-cyan?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

---

## 📌 Executive Summary

The **MDb Movies Financial & Audience Analytics Dashboard** is an entertainment analytics platform built in **Power BI**. It transforms global film industry datasets—spanning production budgets, worldwide box-office revenue, audience ratings, vote counts, genres, film directors, lead actors, and release dates—into interactive business insights.

Evaluating a multi-decade film catalog, the model reveals **$528.25 Billion in Total Revenue**, **$170.52 Billion in Total Production Budget**, **$357.73 Billion in Net Profit**, and an overall **209.79% Return on Investment (ROI)**.

---

## 🖼️ Visual Preview & Media Assets

### 📊 Interactive Dashboard Snapshot
![MDb Movies Analysis Dashboard](dashboard.png)

### 📄 Executive PDF Report
- 📄 **[Download / View PDF Executive Report](report.pdf)** - Deep-dive financial and audience analytics documentation.

---

## 🎯 Business Problem & Analytical Objectives

Film studios and production investors require data-backed strategies to navigate project risks:
1. **Financial ROI vs. Budget**: Does higher production budget consistently yield higher net profit and ROI percentage?
2. **Genre Profitability**: Which film genres (Action, Animation, Sci-Fi, Drama) generate the strongest financial returns relative to their production cost?
3. **Director & Cast Revenue Drivers**: Which directors and lead actors historically deliver the highest box-office revenue per film?
4. **Audience Rating Correlation**: Is there a strong correlation between user vote ratings (IMDb scores) and box-office revenue success?

---

## 🏗️ Data Architecture & Star Schema Model

The dataset was ingested, cleaned, and unpivoted in **Power Query**, establishing a robust dimensional model:

```
                  ┌──────────────────────┐
                  │     Dim_Calendar     │
                  └──────────┬───────────┘
                             │ (1:N)
┌────────────────┐  (1:N)  ┌─┴─────────────────────────┐  (N:1)   ┌────────────────┐
│   Dim_Genre    ├────────►│        Fact_Movies        │◄─────────┤  Dim_Director  │
└────────────────┘         └───────────────────────────┘          └────────────────┘
```

---

## 📐 Key DAX Measures

```dax
// 1. Total Box-Office Revenue ($528.25bn)
Total Revenue = SUM(Fact_Movies[Worldwide_Revenue])

// 2. Total Production Budget ($170.52bn)
Total Budget = SUM(Fact_Movies[Budget])

// 3. Total Net Profit ($357.73bn)
Total Profit = [Total Revenue] - [Total Budget]

// 4. Return on Investment % (209.79%)
ROI % = DIVIDE([Total Profit], [Total Budget], 0)

// 5. Average Audience Rating
Avg Rating = AVERAGE(Fact_Movies[Vote_Average])

// 6. Top Profitable Movie Title
Top Profitable Movie = 
TOPN(1, VALUES(Fact_Movies[Title]), [Total Profit], DESC)
```

---

## 📈 Dashboard Features & Navigation Pages

1. **Financial Performance & ROI Page**:
   - Executive KPIs: Total Revenue ($528.25bn) | Budget ($170.52bn) | Profit ($357.73bn) | ROI (209.79%).
   - Scatter plot comparing Budget vs. Revenue with ROI color spectrum.
   - Top 10 Most Profitable Movies ranking.

2. **Genre & Director Analytics Page**:
   - Profitability matrix by film genre (e.g., Action vs. Animation).
   - Director leaderboard showcasing total revenue produced and average ROI per project.

3. **Audience Reception & Temporal Trends Page**:
   - IMDb rating distribution across budget tiers.
   - Yearly box-office revenue trends from 1980 through recent release years.

---

## 💡 Strategic Industry Takeaways

- **High ROI Genres**: Animation and Sci-Fi demonstrate the highest average ROI percentage despite moderate production budgets.
- **Budget Risk Threshold**: Production budgets exceeding $200M show diminishing returns unless backed by established franchise intellectual property.
- **Audience Impact**: Strong user ratings (7.5+) correlate with longer box-office run legs and higher international sales ratio.

---

## 🛠️ How to Open & Run

1. Clone this repository:
   ```bash
   git clone https://github.com/albashmohandisahmed/mdb-movies-analysis-dashboard.git
   ```
2. Open `dashboard.png` or `report.pdf` to examine the visual layouts and DAX metrics.

---

## 👨‍💻 Author & Contact

**Ahmed Mohamed Abd El Hamid**  
*Data Analyst | Business Intelligence Analyst*  
📍 Cairo, Egypt  
📧 **Email**: [albashmohandisahmed@gmail.com](mailto:albashmohandisahmed@gmail.com)  
🔗 **LinkedIn**: [linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali](https://linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali)  
🐙 **GitHub**: [github.com/albashmohandisahmed](https://github.com/albashmohandisahmed)
