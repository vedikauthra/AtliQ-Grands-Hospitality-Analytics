# AtliQ Grands Hospitality Revenue Analytics Dashboard

An interactive **Power BI dashboard** built to analyze hospitality business performance using real-world hotel booking data. The dashboard combines data modeling, DAX measures, Power Query transformations, and interactive visualizations to present key business metrics, trends, and actionable insights through a user-friendly interface.

## Project Overview
This project presents an interactive Power BI dashboard developed for AtliQ Grands, a chain of luxury hotels across India. The dashboard analyzes historical hotel booking data to monitor revenue performance, occupancy trends, ADR, RevPAR, realization, and cancellation metrics. It enables stakeholders to identify business trends, compare hotel performance, and make data-driven decisions through interactive visualizations and KPI tracking.

## Business Problem
AtliQ Grands experienced declining revenue and market share due to increasing competition and ineffective decision-making. The objective of this project was to analyze historical booking data and build an interactive business intelligence dashboard to support data-driven decisions.

## Objectives
- Analyze hotel revenue performance across properties and cities.
- Monitor key hospitality KPIs including Revenue, RevPAR, ADR, Occupancy %, DSRN, DBRN, DURN, Realisation %, and Cancellation %.
- Compare weekday and weekend performance.
- Evaluate booking platform effectiveness and revenue contribution.
- Identify underperforming hotels and opportunities for operational improvement.
- Enable data-driven decision-making through an interactive Power BI dashboard.

## Tools & Technologies
- Power BI Desktop
- DAX
- Power Query
- Data Modeling
- Microsoft Excel

## Data Source
The project is based on the AtliQ Grands Hospitality dataset provided as part of the Codebasics Power BI Challenge.

### Dataset Information

| Attribute | Value |
|-----------|-------|
| Domain | Hospitality |
| Function | Revenue Analytics |
| Timeline | May 2022 – July 2022 |
| Duration | 3 Months |
| Number of Hotels | 25 |
| Cities | Mumbai, Delhi, Hyderabad, Bangalore |
| Room Categories | Standard, Elite, Premium, Presidential |
| Dataset Files | 5 CSV Files |

### Dataset Files

- **fact_bookings.csv** — [View](Dataset/fact_bookings.csv)
- **fact_aggregated_bookings.csv** — [View](Dataset/fact_aggregated_bookings.csv)
- **dim_hotels.csv** — [View](Dataset/dim_hotels.csv)
- **dim_rooms.csv** — [View](Dataset/dim_rooms.csv)
- **dim_date.csv** — [View](Dataset/dim_date.csv)

## Dashboard Features
- Interactive KPI cards
- Dynamic filters
- Weekly trend analysis
- City-wise analysis
- Property performance comparison
- Room class analysis
- Booking platform analysis
- Custom tooltip pages

## KPIs
| KPI | Description |
|------|-------------|
| Revenue | Total revenue generated |
| RevPAR | Revenue per available room |
| ADR | Average Daily Rate |
| Occupancy % | Percentage of rooms occupied |
| DSRN | Daily Sellable Room Nights |
| DBRN | Daily Booked Room Nights |
| DURN | Daily Utilized Room Nights |
| Realisation % | Percentage of revenue realized |
| Cancellation % | Percentage of cancelled bookings |

## Dashboard Preview
![Executive Dashboard](Dashboard%20Screenshots/Executive%20Dashboard.png)

## Live Dashboard

Explore the interactive Power BI dashboard here:

🔗 **Power BI Report:** https://app.powerbi.com/links/di1f1KE3Mv?ctid=85be5359-6429-4ebe-aee8-d07c39bf2dca&pbi_source=linkShare

## Key Business Insights

### Revenue Insights

- The hotel chain generated a total revenue of **₹1.69 Billion** during the analysis period, demonstrating strong overall business performance.
- **Luxury hotels contributed 61.62%** of the total revenue, significantly outperforming Business hotels (**38.38%**), making the Luxury segment the primary revenue driver.
- Revenue followed a recurring weekly pattern, with **weekends consistently generating higher revenue than weekdays**, indicating increased customer demand during weekends.

---

### Pricing & Revenue Performance

- The **Average Daily Rate (ADR)** remained stable at approximately **₹12,696**, indicating a consistent pricing strategy throughout the analysis period.
- **Revenue per Available Room (RevPAR)** averaged **₹7,337** and closely followed occupancy trends, highlighting the relationship between room utilization and revenue generation.
- Higher ADR and RevPAR values during weekends suggest improved pricing power and better revenue optimization during peak demand.

---

### Occupancy & Capacity Insights

- The overall **Occupancy Rate** was **57.79%**, indicating that nearly **42% of available room inventory remained unoccupied** on average.
- **Daily Sellable Room Nights (DSRN)** remained constant at **2,528**, confirming that hotel room inventory did not change during the analysis period.
- Since room inventory remained fixed, fluctuations in revenue and occupancy were primarily driven by customer demand rather than changes in capacity.

---

### Booking & Customer Behaviour

- **Weekend occupancy consistently exceeded weekday occupancy**, reflecting stronger leisure travel demand during weekends.
- The overall **Realisation Percentage** was **70.14%**, demonstrating consistent revenue realization despite booking cancellations and no-show customers.
- The overall **Cancellation Rate** was **24.84%**, indicating that approximately one out of every four bookings was cancelled. Reducing cancellations presents an opportunity to improve realized revenue without increasing hotel capacity.

---

### Business Recommendations

- Focus marketing campaigns on weekdays to improve occupancy during lower-demand periods.
- Continue leveraging premium pricing strategies during weekends when demand is highest.
- Implement measures to reduce booking cancellations, such as flexible pricing policies, booking confirmations, or loyalty incentives.
- Strengthen the Luxury hotel segment while identifying opportunities to improve the performance of Business hotels.
- Monitor property-level performance regularly to identify underperforming hotels and optimize operational strategies.

## Skills Demonstrated
- Data Cleaning
- Data Modeling
- KPI Development
- Dashboard Design
- Interactive Reporting
- Business Intelligence

## License

This project is licensed under the [MIT License](LICENSE).

## Author
Vedika Uthra

**B.Tech Computer Science Engineering**<br>
Jaypee Institute of Information Technology, Noida




