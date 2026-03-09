# 📊 Meta Ads Performance Analysis Dashboard

## 📝 Project Overview
This project focuses on analyzing **Meta (Facebook & Instagram) advertising campaign performance** using Power BI. The goal is to evaluate campaign effectiveness, understand audience engagement patterns, and provide data-driven insights to optimize marketing strategies.

The dashboard tracks key metrics such as impressions, clicks, engagements, and conversions to help marketing teams make better decisions regarding targeting, budget allocation, and campaign performance.

---
<img width="780" height="401" alt="Screenshot 2026-03-09 230124" src="https://github.com/user-attachments/assets/49ed1913-9260-437e-bc92-560d7db3b595" />

<img width="780" height="401" alt="Screenshot 2026-03-09 230342" src="https://github.com/user-attachments/assets/557c57f7-4340-472f-b112-90d9b0aadb8e" />


## 🎯 Business Problem

Marketing teams run multiple advertising campaigns across platforms, but identifying which specific campaigns, audiences, and ad formats perform best can be challenging. 

This project creates a **centralized performance dashboard** that allows stakeholders to:
* **Monitor** campaign performance in real-time.
* **Identify** high-performing ad formats.
* **Analyze** audience engagement by demographics and geography.
* **Optimize** advertising budgets for better ROI.

---

## 🗂️ Dataset Description
The dataset follows a **Star Schema Data Model** and includes:

1. **`ad_events` (Fact Table):** User interactions (impressions, clicks, comments, shares, and purchases).
2. **`ads`:** Advertisement details (platform, ad type, targeting).
3. **`campaigns`:** Campaign-level data (budget allocation, duration).
4. **`users`:** Demographic information (gender, age group, location, interests).

---

## 📈 Key Performance Indicators (KPIs)
The following metrics were calculated using **DAX**:

| Metric | Description | Formula |
| :--- | :--- | :--- |
| **CTR** | Click-Through Rate | $Clicks / Impressions$ |
| **Engagement Rate** | User interaction level | $Engagements / Impressions$ |
| **Conversion Rate** | Sales efficiency | $Purchases / Clicks$ |
| **Purchase Rate** | Overall success | $Purchases / Impressions$ |

---

## 🖥️ Dashboard Features
* **Audience Insights:** Donut charts for Gender and Bar charts for Age Group.
* **Geographic Analysis:** Map visualizations identifying top-performing countries.
* **Time-Based Trends:** Calendar heat maps and hourly engagement analysis.
* **Platform Comparison:** Performance breakdown between Facebook vs. Instagram.

---

## 💡 Key Insights
* **Format Performance:** Video and Story ads outperform static image or carousel ads.
* **Top Audience:** Young adults (18–30) are the most active segment.
* **Timing:** Engagement peaks during afternoon and evening hours.
* **Optimization Need:** High engagement but low purchase conversion suggests a need to optimize **landing pages** and **retargeting strategies**.

---

## 🛠️ Tools & Technologies Used
* **Power BI:** Data visualization and dashboard development.
* **DAX (Data Analysis Expressions):** Complex KPI calculations.
* **Power Query:** Data transformation and ETL.
* **Data Modeling:** Star schema relationship design.

---

## 📂 Project Structure
```text
Meta-Ads-Performance-Analysis
│
├── Data
│   ├── ad_events.csv
│   ├── ads.csv
│   ├── campaigns.csv
│   └── users.csv
│
├── Dashboard
│   └── Meta_Ads_Performance.pbix
│
├── Documentation
│   ├── Business Requirements Document
│   ├── Domain Knowledge Document
│   └── Dashboard Insights
│
└── README.md
```

## 🚀 Getting Started

To explore this project locally, follow these steps:

### 1. Clone the Repository
Open your terminal or command prompt and run the following commands:

```bash
# Clone the repository
git clone [https://github.com/your-username/Meta-Ads-Performance-Analysis.git](https://github.com/your-username/Meta-Ads-Performance-Analysis.git)

# Navigate into the project directory
cd Meta-Ads-Performance-Analysis
```
