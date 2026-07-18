# Healthcare Visitor Analytics (Power BI)

Interactive Power BI dashboard for hospital visitor analytics, built by [Sova Kushwaha](https://github.com/sovakushwaha).

This project turns hospital visitor records into clear operational insights covering visit timing, wait times, demographics, department referrals, and satisfaction. It uses Power Query for cleaning and shaping, a modeled relationship layer, and DAX measures for KPI reporting.

**Portfolio:** [sovakushwaha.github.io](https://sovakushwaha.github.io/)  
**Contact:** mahatosova618@gmail.com

## Dashboard preview

<p align="center">
  <img src="dashboard/overview.jpg" alt="Healthcare visitor analytics dashboard overview" width="900" />
</p>

<p align="center"><em>Overview page: visit trends, timing mix, and operational KPIs</em></p>

<p align="center">
  <img src="dashboard/insights.jpg" alt="Healthcare visitor analytics dashboard insights view" width="900" />
</p>

<p align="center"><em>Insights page: wait times, demographics, referrals, and satisfaction</em></p>

## What’s included

| Path | Description |
|------|-------------|
| `data/healthcare_visitors.xlsx` | Source visitor dataset |
| `report/healthcare_visitor_analytics.pbix` | Interactive Power BI report |
| `dashboard/overview.jpg` | Dashboard overview screenshot |
| `dashboard/insights.jpg` | Additional dashboard view |
| `docs/analysis-notes.md` | Business questions and recommendations |

## Skills demonstrated

- Power BI Desktop report design
- Power Query (ETL: cleaning, normalization, imputation)
- Data modeling and table relationships
- DAX measures for aggregations and KPIs
- Business storytelling for healthcare operations

## Dataset fields

Date, visitor ID, gender, age, race, moment (AM/PM), weekday/weekend flag, admin flag (patient vs non-patient), department referral, and satisfaction score.

## Key findings

### Visit trends
- Daily visits tend to rise through the month, peak near month-end, then drop on the final day.
- Visitor volume rose from April to October, pointing to seasonal demand patterns.
- Year-over-year visits increased by **5.8%** from 2019 to 2020.
- Quarters 2 and 3 were about **53.9%** busier than quarters 1 and 4.

### Timing patterns
- AM and PM traffic is nearly even (AM higher by about **0.6%**).
- Mondays and Wednesdays are the busiest weekdays; Fridays are the quietest.
- Weekday visits are about **148.83%** higher than weekend visits.

### Wait times
- Average wait is about **35 minutes**.
- **90.9%** of visitors wait between 20 and 60 minutes.
- Only **9.1%** wait 10–20 minutes, which is a clear service-improvement opportunity.

### Demographics and service mix
- Age groups from 0–75 appear at similar rates; visitors aged 75+ are about **5.04%**.
- White and African American visitors form the largest groups; Pacific Islander and Native American groups together are about **11.37%**.
- Male visitors outnumber female visitors by about **4.86%**.
- Average satisfaction is about **5/10**.
- General Practice and Orthopedics make up about **30.75%** of referred traffic; non-referred visitors are about **58.67%**.
- Registered patients and non-registered visitors are almost evenly split (~50/50).

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Open `report/healthcare_visitor_analytics.pbix`.
3. If prompted to refresh data, point the source to `data/healthcare_visitors.xlsx`.
4. Explore filters, slicers, and KPI cards interactively.

## Project structure

```text
healthcare-visitor-analytics-powerbi/
├── data/
│   └── healthcare_visitors.xlsx
├── dashboard/
│   ├── overview.jpg
│   └── insights.jpg
├── docs/
│   └── analysis-notes.md
├── report/
│   └── healthcare_visitor_analytics.pbix
├── LICENSE
└── README.md
```

## License

MIT License. See [LICENSE](LICENSE) for copyright and permission details.
