<div align="center">

# Global Superstore: Sales Growth Analysis

A Power BI report that shows a sales team where sales can grow, through which markets, reps and products, without losing margin.

![Power BI](https://img.shields.io/badge/Power%20BI-Report-F2C811?logo=powerbi&logoColor=black)
![Pages](https://img.shields.io/badge/pages-5-0E7C86)
![Data](https://img.shields.io/badge/data-51K%20order%20lines-667085)
![Method](https://img.shields.io/badge/method-Design%20Thinking-12B76A)

**[View the full report (PDF)](report/superstore_analysis.pdf)**

</div>

---

## Project snapshot

| | |
|---|---|
| **Repository** | `superstore_analysis` |
| **Purpose** | Find where sales can grow (markets, countries, products, sales reps) while keeping margin |
| **Stakeholder** | Senior Sales Manager, with the Product Manager |
| **Report** | superstore_analysis: Executive Summary, Market Analysis, Sales Representative, Product Analysis, Insight & Recommendation |
| **Canvas** | 5 report pages, 16:9, one screen each, custom light theme |
| **Model** | `Orders` fact with `Return` (by Order ID), `People` (by Region) and a Date table |
| **Authoring** | Power BI Desktop, Power Query (M), DAX |
| Dataset | Global Superstore, 3 CSV files: 51,281 order lines (01/2011 – 12/2014), 25,035 orders, 1,590 customers, 7 markets, 13 sales reps |
| Full report | [superstore_analysis.pdf](report/superstore_analysis.pdf) |

## Process

```mermaid
flowchart LR
    A[Raw data<br/>3 CSV files] --> B[Load & clean<br/>Power Query]
    B --> C[Data model<br/>+ Date table]
    C --> D[Measures<br/>DAX]
    D --> E[5 report pages]
    E --> F[Insight &<br/>recommendation]
    F -. review & iterate .-> E
```

### Data cleansing & preparation

- 3 CSV files loaded into Power Query with the Text/CSV connector (Get Data → Text/CSV)
- `Orders` as the fact table, linked to `Return` by Order ID and to `People` by Region, plus a Date table
- Returned orders flagged on each order line (`Is_Returned`), and days to ship added (`Ship Days`)
- Region name fixed so the EMEA sales rep matches (`AMEA` in People, `EMEA` in Orders)
- Customers counted by Customer ID, because one customer name can have several IDs

### Dashboard design

- Built around one stakeholder (Senior Sales Manager) and one need: expand sales safely
- One North Star metric (Sales) with two guardrails (Profit Margin, Return Rate)
- A growth formula in 3 layers: Sales = Customers × Orders per Customer × AOV, and AOV = Units per Order × Avg Price per Unit
- 5 pages, each answering one question: summary → markets → sales reps → products → recommendation
- Every page reads top to bottom: KPI cards vs last year → main breakdown → detail
- Chart titles written as questions; shared slicers (Year, Market) and page navigation
- Light theme with one teal accent; red used only for below-company or loss

Full planning walkthrough: [design thinking](docs/design-thinking.md).

## Dashboard experience

| Page | Question it answers | Contents |
|---|---|---|
| **Executive Summary** | Is sales growing, and is it more orders or bigger orders? | 8 KPI cards vs last year with sparklines (Sales, Orders, AOV, Units per Order, Avg Price per Unit, Profit, Profit Margin, Return Rate), monthly sales & profit, monthly orders & AOV, performance by region, category and segment mix |
| **Market Analysis** | Which markets drive growth, and through which driver? | Sales and growth by market, growth / margin / return rate vs company, driver table (Customers, Orders per Customer, AOV, Repeat Rate vs last year), top 10 by breakdown, country check of profit and return rate |
| **Sales Representative** | Which reps grow faster than the company and keep margin? | Growth × margin bubble per rep, monthly sales vs last year, sales rep scorecard, sales by rep vs last year |
| **Product Analysis** | Which sub-categories drive growth: volume or price? | 5 KPIs (Units, Avg Price per Unit, Units per Order, Loss-making products, Return loss), return rate vs profit, volume vs price effect, top 15 products, growth and margin by sub-category |
| **Insight & Recommendation** | Where should we grow next? | 6 finding cards with the key numbers, 4 recommendations (2 grow, 2 optimize), each with goal, success metric, risk, leading metric and evidence |

**Navigation and filters.** A header bar on every page holds the page buttons. Pages 1–4 share the **Year** and **Market** slicers; the Executive Summary and Market pages also have **Category**, and the Sales Rep page has **Person**. Every KPI card shows the current value, last year's value and the change. Some visuals have their own dropdown: *Top 10 sales by breakdown* switches between country, region, segment and sub-category, and *Top 15 products* switches between fastest growing, highest sales, biggest loss and most returned.

<details>
<summary>Screenshots of all pages</summary>

| | |
|---|---|
| ![Executive Summary](src/img/01-executive-summary.png) | ![Market Analysis](src/img/02-market-analysis.png) |
| **Executive Summary** | **Market Analysis** |
| ![Sales Representative](src/img/03-sales-representative.png) | ![Product Analysis](src/img/04-product-analysis.png) |
| **Sales Representative** | **Product Analysis** |
| ![Insight & Recommendation](src/img/05-insight-recommendation.png) | |
| **Insight & Recommendation** | |

</details>

## Key findings

- **Growth is strong and healthy:** sales grew +23.9% a year, from $2.26M (2011) to $4.30M (2014), while margin stayed between 11.0% and 11.9%.
- **More orders, not bigger orders:** in 2014 orders rose +26.9% while the average order value stayed flat ($504 vs $507).
- **EU is the growth engine:** +29.6% a year and +36.8% in 2014, at 12.7% margin, but 5 EU countries lose money (-$79.0K in total).
- **EMEA grows without profit:** +30.3% a year at only 5.4% margin. Tables lose -$64.1K over the period (-8.5% margin).

**Recommendations:** Grow EU first through France, Germany and the UK; push one lever each in APAC (India), the US (Copiers & Accessories) and LATAM (Mexico's returns); then review prices in EMEA and fix the lowest-margin sub-categories (Tables, US Machines).

## Get started

### Just view the report

Open [`report/superstore_analysis.pdf`](report/superstore_analysis.pdf) in a browser. No software needed.

### Open it in Power BI

1. Clone the repository:

   ```bash
   git clone https://github.com/thanhtaivu/superstore_analysis.git
   cd superstore_analysis
   ```

   Or click **Code → Download ZIP** on GitHub and unzip it.

2. Open `report/superstore_analysis.pbix` in Power BI Desktop. The data is already loaded inside the file, so the report works straight away.
3. Use the Year and Market slicers at the top, and the buttons to move between pages.

## Project structure

```
superstore_analysis/
├── README.md                          # Project overview (this file)
├── docs/
│   └── design-thinking.md             # How the dashboard was planned, step by step
├── report/
│   ├── superstore_analysis.pbip       # Power BI project file
│   ├── superstore_analysis.pbix       # Power BI report (open in Power BI Desktop)
│   └── superstore_analysis.pdf        # PDF export of all 5 pages
└── src/
    ├── data/
    │   ├── README.md                  # What is in each data file
    │   ├── Orders.csv                 # Fact: order lines, 01/2011 – 12/2014
    │   ├── Return.csv                 # Lookup: returned orders
    │   └── People.csv                 # Lookup: sales rep per region
    ├── img/                           # Page screenshots used in this README
    └── theme/
        └── superstore-light-theme.json  # Custom light report theme
```

---

[Thanh Tai Vu](https://github.com/thanhtaivu)
