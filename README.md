# UK Real Estate Market — Performance Intelligence Report

<p align="center">
  <strong>Power BI | Real Estate Analytics | Business Intelligence</strong>
</p>

<p align="center">
  An interactive Power BI solution designed to analyse UK residential real estate performance across sales, rentals, agent productivity, market conditions, lead funnels, and buyer affordability.
</p>

---

## 📊 Live Report

**[View the Interactive Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiY2VjZGQ0M2EtNjE2My00MzNiLWFjMmItYmQ4ZDJjZjk3YjVlIiwidCI6IjhhY2M5ZWEzLWU2NTQtNDE3MS04NjQzLWVmNTllM2MxYzcwMyJ9)**

> Explore the report using the in-report navigation, slicers, dynamic metrics, scenario parameters, custom tooltips, and anomaly analysis.

---

# 🏠 About the Project

The **UK Real Estate Market: Performance Intelligence Report** is an end-to-end Power BI analytics solution designed to provide a comprehensive view of a UK residential real estate business.

Rather than presenting a single dashboard, the solution is structured as a guided analytical experience covering four major commercial perspectives:

* 🏠 Sales Performance
* 🏘️ Rental Market
* 👤 Agent Performance
* 💷 Buyer Affordability

The report contains:

* A dedicated landing page
* Six analytical pages
* Six custom tooltip pages
* One hidden drillthrough/anomaly investigation page
* In-report page navigation
* A 12-table star schema
* Approximately 90 DAX measures

In total, the report contains **14 pages**.

---

# 🎯 Business Objectives

The solution was designed to help answer questions such as:

* How is the UK residential property market performing?
* How are sales and rental revenues trending?
* Which regions generate the highest property revenue?
* Which agents are driving the strongest performance?
* How does agent performance compare against agency averages?
* How is the lead funnel converting?
* Which regions show stronger or weaker market conditions?
* How affordable is property for different buyer segments?
* How do mortgage rates and LTV assumptions affect affordability?
* Which regional property prices represent potential anomalies?

---

# 📑 Report Structure

## Landing Page

The report begins with a custom HTML-powered landing page.

### Features

* Custom HTML design
* "Enter Report →" action button
* Direct navigation to Executive Overview
* DAX-driven HTML rendering

The entire landing page is rendered through a single DAX measure:

```text
Tbl_Measures.HTML - Landing Page
```

This avoids relying on a collection of native Power BI visuals for the cover experience.

---

# 1. Executive Overview

The Executive Overview provides the primary portfolio snapshot.

### KPI Cards

* Market Temperature
* Rolling 12M Average Price
* Total Rental Income
* Total Sales Revenue
* Total Transactions

### Visuals

* Sale Price by Transaction Date
* Rolling 12M Average Sale Price
* Listing vs Transaction Date Revenue Timing

### Slicers

* Region
* Buyer Type
* Property Type
* Date

---

# 2. Sales Performance

The Sales Performance page focuses on transaction-level property sales analytics.

### Analysis

* Monthly transaction trends
* Sales revenue by region
* Regional sale price premium vs UK
* Average sale price by EPC rating
* Performance by property type

### KPI Cards

* Total Sales Revenue
* Average Sales Revenue
* Average Discount %
* Price-to-Asking Ratio

### Slicers

* Property Type
* Region
* Year
* Quarter

---

# 3. Agent Performance

The Agent Performance page provides a scorecard-style view of individual and organisational performance.

### Analysis

* Revenue by Agent
* Days on Market vs Agency Average
* Transactions by Seniority
* Agent Conversion Rank
* Agent Percentile Band
* Agent Scorecard

### KPI Cards

* Top Agent
* Agent Revenue
* Total Commission
* Average Target Achievement

### Slicers

* Region
* Agency
* Seniority
* Year

---

# 4. Rental Market

The Rental Market page analyses the lettings portfolio.

### Analysis

* Average Monthly Rental by Region
* Rental Income Trend
* Rental Portfolio Detail

### KPI Cards

* Active Rentals
* Average Gross Rental Yield
* Average Net Rental Yield
* Average Monthly Rental
* Total Rental Income

### Slicers

* Region
* Tenant Type
* Rental Status
* Year

---

# 5. Market Pulse & Funnel

This page combines market intelligence with sales pipeline analysis.

### Visuals

* UK Regional Market Temperature Shape Map
* Temperature Gauge
* Lead Funnel Stages
* Price Momentum %
* Regional Market Signals

### KPI Cards

* Active Listings
* Funnel Conversion Rate
* Market Temperature
* Total Leads
* Withdrawn Rate

### Slicers

* Region
* Year
* Lead Source
* Lead Stage

---

# 6. Buyer & Affordability

The Buyer & Affordability page focuses on buyer segmentation and property affordability modelling.

### Dynamic Metric Selection

A **Select Metric** slicer powered by:

```text
DIM_MetricSelector
```

allows the headline KPI to dynamically switch between available metrics.

### What-If Scenario Modelling

Two scenario controls allow users to explore:

* LTV Scenario
* Mortgage Rate Scenario

These are powered by:

```text
DIM_LTVParameter
DIM_MortgageRateParameter
```

### Analysis

* Buyers by Type
* Buyers by Nationality Group
* Average Income by Buyer Type
* SDLT Liability by Buyer Type & Price Band
* Buyer Segment Detail

### KPI Cards

* Affordability Index
* Average SDLT Liability
* Monthly Mortgage Payment
* New-Build %

---

# 🔍 Hidden Analytics & Investigation

The report includes several hidden analytical pages.

## Custom Tooltip Pages

Six tooltip pages provide contextual information when users hover over visuals:

* Rolling 12M Average Price
* Transactions Trend
* Agent Revenue
* Rental Income Trend
* Lead Funnel
* Buyers by Type

Each tooltip is powered by a dedicated HTML-content visual and DAX measure.

## Regional Anomaly Detection

A hidden page called:

```text
Regional Z-Score Anomaly Detection (Sale Price)
```

contains a scatter chart designed to investigate boroughs whose sale prices deviate significantly from their regional average.

The page is intentionally hidden from the normal page navigator and view mode.

---

# ⚙️ Key Features

## 🧩 HTML-Content KPI Cards

The report uses HTML Content visuals extensively to create custom KPI cards and dynamic text.

The same approach is used for:

* KPI tiles
* Landing page
* Page introduction text
* Tooltip content

Each visual is driven by a DAX string measure stored in:

```text
Tbl_Measures
```

This provides greater control over:

* Formatting
* Conditional styling
* Typography
* Dynamic copy

---

## 🔄 Dynamic Metric Switching

The Buyer & Affordability page contains a dynamic metric selector backed by:

```text
DIM_MetricSelector
```

A dedicated measure:

```text
KPI Card - Selected Metric
```

determines which metric drives the headline KPI.

This allows a single KPI card to respond dynamically to the user's selection.

---

## 🎚️ What-If Scenario Modelling

The report includes interactive affordability scenarios using:

```text
DIM_LTVParameter
DIM_MortgageRateParameter
```

Users can adjust:

* Loan-to-Value assumptions
* Mortgage interest rate assumptions

The selected scenarios feed directly into affordability and mortgage-payment calculations.

---

## 🖱️ Custom Tooltip Experience

Six dedicated tooltip pages replace standard Power BI tooltips with custom HTML-based experiences.

Each tooltip contains a dedicated HTML visual connected to a corresponding DAX measure.

This provides a more controlled and branded interaction when users hover over report visuals.

---

## 🗺️ UK Market Temperature

The Market Pulse & Funnel page combines:

* UK regional shape map
* Temperature gauge
* Market Temperature Score
* Market Temperature RAG

This provides an at-a-glance view of regional market conditions across England, Wales and Scotland.

---

## 📐 Statistical Banding & Anomaly Detection

The report converts raw metrics into performance classifications and statistical indicators.

Key measures include:

```text
Agent Percentile Band
Agent Conversion Rank
Regional Z-Score
Z-Score Flag
```

These are used to identify:

* High-performing agents
* Conversion rankings
* Regional outliers
* Property price anomalies

The anomaly analysis is surfaced through tables and the hidden regional Z-score scatter page.

---

## 🧭 In-Report Navigation

The report uses a consistent page-navigation experience across the analytical pages.

Users can move between report sections through a custom page navigator, while the landing page uses:

```text
Enter Report →
```

to start the analytical journey.

---

# 🧱 Data Model

The solution uses a **12-table star schema** consisting of three fact tables, shared dimensions, parameter tables, and a dedicated measures hub.

| Table                       | Type         | Description                                                                      |
| --------------------------- | ------------ | -------------------------------------------------------------------------------- |
| `FACT_Transactions`         | Fact         | Property sale transactions used for sales revenue, price and price-band analysis |
| `FACT_Rentals`              | Fact         | Rental and lettings records used for rental income and yield analysis            |
| `FACT_Leads`                | Fact         | Sales pipeline records used for funnel and conversion analysis                   |
| `DIM_Property`              | Dimension    | Property type, region, borough and EPC attributes                                |
| `DIM_Agent`                 | Dimension    | Agent, agency, region and seniority information                                  |
| `DIM_Buyer`                 | Dimension    | Buyer type and nationality segmentation                                          |
| `DIM_Calendar`              | Dimension    | Date, quarter, year and year-month attributes                                    |
| `DIM_FunnelStage`           | Dimension    | Lead funnel stage definitions and ordering                                       |
| `DIM_MetricSelector`        | Parameter    | Dynamic metric selection                                                         |
| `DIM_LTVParameter`          | Parameter    | LTV scenario parameter                                                           |
| `DIM_MortgageRateParameter` | Parameter    | Mortgage rate scenario parameter                                                 |
| `Tbl_Measures`              | Measures Hub | Centralised DAX measure table                                                    |

> **Note:** The table and column names above are taken directly from the report's visual query definitions. Row counts and underlying DAX formulas are not exposed through the static HTML report and therefore have intentionally not been estimated.

---

# 🧠 Power BI Techniques Demonstrated

This project demonstrates practical implementation of:

* Star schema modelling
* Multiple fact tables
* Shared dimensions
* DAX measures
* Time intelligence
* Rolling 12-month calculations
* Dynamic KPI cards
* HTML Content visuals
* DAX-generated HTML
* Dynamic text
* Field-parameter-style metric switching
* What-if parameters
* Affordability modelling
* Custom tooltip pages
* Page navigation
* Statistical ranking
* Percentile banding
* Z-score analysis
* Anomaly detection
* Shape maps
* Conditional formatting
* Funnel analysis
* Revenue timing analysis

---

# 🛠️ Technology Stack

### Business Intelligence

* Microsoft Power BI
* Power BI Service

### Data Modelling & Analytics

* Star Schema
* DAX
* Time Intelligence
* Statistical Analysis
* What-If Parameters

### Visualisation

* Power BI Native Visuals
* HTML Content Visuals
* Custom Tooltip Pages
* Shape Map
* Gauge
* Funnel Chart
* Dynamic KPI Cards

### Web

* HTML
* CSS
* DAX-generated HTML

---

# 📂 Repository Structure

```text
UK-Real-Estate-Performance-Intelligence/
│
├── index.html
├── README.md
│
├── assets/
│   ├── images/
│   │   ├── landing-page.png
│   │   ├── executive-overview.png
│   │   ├── sales-performance.png
│   │   ├── agent-performance.png
│   │   ├── rental-market.png
│   │   ├── market-pulse.png
│   │   └── buyer-affordability.png
│   │
│   └── screenshots/
│
└── docs/
```

---

# 📊 Report Coverage

| Area          | Coverage                                          |
| ------------- | ------------------------------------------------- |
| Sales         | Revenue, transactions, discounts, price-to-asking |
| Rentals       | Rental income, yields, active rentals             |
| Agents        | Revenue, conversion, seniority, ranking           |
| Market        | Temperature, price momentum, regional signals     |
| Leads         | Funnel stages, conversion, sources                |
| Buyers        | Buyer segmentation, income, nationality           |
| Affordability | LTV, mortgage rate, payment modelling             |
| Anomalies     | Regional Z-score and price deviations             |

---

# 🚀 Live Project

The published Power BI report is embedded into the project's HTML landing page.

**[View Live Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiY2VjZGQ0M2EtNjE2My00MzNiLWFjMmItYmQ4ZDJjZjk3YjVlIiwidCI6IjhhY2M5ZWEzLWU2NTQtNDE3MS04NjQzLWVmNTllM2MxYzcwMyJ9)**

---

# 👤 Author

**Surya Sundar Kumar Surla**

**Business Intelligence | Power BI | Data Analytics**

GitHub: **[@suryasundarkumarsurla](https://github.com/suryasundarkumarsurla)**

---

## ⭐ Project Highlights

This project demonstrates the ability to move beyond basic Power BI dashboards and build a complete analytical product combining:

**Data Modelling → DAX → Statistical Analysis → Dynamic UX → Scenario Modelling → Business Insights**

The focus is not only on presenting numbers, but on creating an interactive decision-support experience for different business stakeholders.
