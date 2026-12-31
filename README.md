# Healthcare Outpatient Analytics Dashboard

An interactive Power BI dashboard that transforms simulated outpatient healthcare data into actionable business intelligence for hospital administrators, department managers, and policy analysts.

[**View Live Dashboard →**](https://app.powerbi.com/view?r=eyJrIjoiMmZlMWUzMTUtODgzNS00YzIyLWIzZDktMmJmNWIwNWY2ODg0IiwidCI6IjA2ZTY5ZDRmLTU5YTEtNGEzNC05NTc1LTE4ZDk4ZDhiMDRhYiIsImMiOjEwfQ%3D%3D&pageName=37a7697b2a9b000c0a84)

> **資料說明 / Data notice:** 本專案使用 AI 產生的模擬門診資料，不含真實病患、醫師或醫院資訊。All data is simulated; hospitals, physicians and patients are fictional.

---

## Project Overview

This project demonstrates how healthcare outpatient records can be modeled, cleaned, and visualized in Power BI to support data-driven decision-making. The dashboard consolidates metrics across hospitals, departments, and physicians into a single interactive experience.

Key capabilities include:

- **Executive-level summaries** — nationwide outpatient volume, patient distribution, and trend monitoring
- **Hospital benchmarking** — cross-facility and regional performance comparison with drill-through filters
- **Physician workload analysis** — outpatient volume, department allocation, and individual performance profiles

The result is a self-service analytics layer that helps stakeholders move from raw operational data to clear, evidence-based insights without relying on static reports.

---

## Project Objectives

| Objective | Description |
|-----------|-------------|
| Performance monitoring | Track outpatient service volume and efficiency across facilities and time periods |
| Workload visibility | Monitor physician staffing levels and patient load to identify capacity gaps |
| Comparative analysis | Benchmark hospitals and departments to surface high and low performers |
| Trend discovery | Reveal seasonal patterns and long-term shifts in medical service demand |
| Decision support | Equip healthcare managers with interactive tools for resource planning and policy review |

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Visualization | Microsoft Power BI |
| Data transformation | Power Query |
| Data modeling & metrics | DAX (Data Analysis Expressions) |
| Source preparation | Microsoft Excel |

---

## Dashboard Preview

### Taiwan Healthcare Overview

Simulated outpatient statistics, patient distribution, hospital performance rankings, and monthly trend analysis.

![Taiwan Healthcare Overview](images/dashboard/全台醫療總覽.png)

### Physician Workforce & Outpatient Load

Physician profiles, outpatient volume by provider, department distribution, and individual performance metrics.

![Physician Workforce and Outpatient Load Analysis](images/dashboard/醫師人力與門診負荷分析.png)

### Hospital Analysis (Interactive)

Interactive hospital comparison, department-level performance, and regional breakdown with cross-filtering and drill-through navigation.

![Interactive Hospital Analysis](images/dashboard/醫院分析（互動）.png)

---

## Project Structure

```
Healthcare-Outpatient-Analytics-Dashboard/
├── README.md                          # Project documentation
└── images/
    ├── dashboard/                     # Dashboard page screenshots
    │   ├── 全台醫療總覽.png
    │   ├── 醫師人力與門診負荷分析.png
    │   └── 醫院分析（互動）.png
    └── doctors/                       # Supplementary physician assets
        └── README.md
```

> The Power BI report (`.pbix`) and source datasets are maintained separately. This repository serves as the public-facing project showcase and documentation hub.

---

## Future Improvements

- [ ] **Automated data refresh** — Connect to a live data source or scheduled pipeline to replace manual Excel updates
- [ ] **Expanded KPI library** — Add metrics such as average wait time, no-show rate, and revenue per visit
- [ ] **Predictive analytics** — Introduce forecasting models for outpatient demand and staffing needs
- [ ] **Mobile-optimized layout** — Refine report pages for tablet and phone consumption
- [ ] **Role-based views** — Create tailored report pages for executives, department heads, and clinical staff
- [ ] **Open dataset documentation** — Publish data dictionary and field definitions alongside the dashboard

---

## Author

**Shan-Wei Chang (張繕薇)**

- GitHub: [@guan-a311669](https://github.com/guan-a311669)
- Email: [a311669@gmail.com](mailto:a311669@gmail.com)

---

*Built with Power BI · Healthcare Analytics · Business Intelligence*
