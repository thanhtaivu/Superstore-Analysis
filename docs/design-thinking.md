# Design Thinking: how the dashboard was planned

There is no single standard template for Design Thinking, so this document describes how it was understood and applied in this project. Two ideas guided every decision:

- **Human centric:** know who the dashboard is for, and how they take in information.
- **Problem space:** know exactly which problem is being solved. Here the problem is **growth**, not margin. Margin and returns are guardrails: they keep growth healthy, but they are not the goal. Anything that does not help answer the growth question gets cut.

```mermaid
flowchart LR
    E[1. Empathize<br/>look wide] --> D[2. Define POV<br/>look deep]
    D --> I[3. Ideate]
    I --> P[4. Prototype]
    P --> R[5. Review]
    R -. iterate .-> E
```

---

## 1. Empathize: who is this for?

### 5W1H

| Question | Answer |
|---|---|
| Who reads it? | **Senior Sales Manager** (main), with the Product Manager |
| What problem does it solve? | The company needs to grow sales, but it is not clear which markets, countries and products to invest in to grow safely (more sales while keeping margin) |
| When and where? | The monthly or quarterly business review and the yearly plan, on a laptop or a meeting screen. The flow starts at the Executive Summary, picks a market, goes deeper by sales rep and product, and ends at Insight & Recommendation |
| Why now? | To find sources of sales growth that are big enough and profitable. Profit Margin and Return Rate are guardrails, not a replacement for the growth goal. Targets and budget still need to be confirmed with the stakeholder |
| How do they decide? | Check sales growth vs last year and vs the company → compare markets by size, growth, margin and return rate → drill into country, sales rep and product → pick a focus, discuss resources and a test. The dashboard does not decide; it gives the evidence |

### Empathy map

| | |
|---|---|
| **Thinks and feels** | Wants to find markets big enough to make a difference, or new markets with room to grow. Fears putting resources in the wrong place, or growing sales while the quality of growth (margin) drops. |
| **Sees** | 2014 sales of $4.30M, +26.3% vs 2013, at 11.7% margin. The growth came from more orders (+26.9%), while the average order value stayed flat ($504 vs $507). |
| **Says** | "Where should we invest, what should we sell, and who should do it?" Starts at the overview, compares markets, then drills into country, sales rep and category and discusses with the team. |
| **Pains** | Hard to tell which markets or countries can add real growth. Not clear which product groups or sales teams to prioritise when resources are limited. |
| **Gains** | The right focus and order for spending resources; sales growth with margin under control; a basis to test ideas and learn fast. |

**The need, as one verb:** *expand.*

### Key questions

1. How much is the business growing, and is margin holding?
2. Does growth come from more customers, more orders per customer, or bigger orders (Customers × Orders per Customer × AOV)?
3. Which markets, sub-categories and sales reps drive growth, and through which leading metric?

### The dataset

3 tables: 1 fact (`Orders`, 51,281 order lines, 2011–2014) and 2 lookup tables (`Return` by Order ID, `People` by Region), plus a Date table built in Power BI. See [data overview](../src/data/README.md).

---

## 2. Define the point of view: what to measure

### North Star and guardrails

| | North Star: Sales |
|---|---|
| **Value it measures** | Sales in the period: the size of the business and of its growth. It splits by market, product and sales rep |
| **Success looks like** | Sales grow vs the same period last year without trading off quality: margin stays around 11–12% and the return rate does not rise |
| **Why this metric** | It fits the "expand" problem and breaks down across all four views |

**Guardrails:** Profit Margin (Profit = Sales × Margin) and Return Rate (Returned Sales = Sales × Return Rate).

### Growth formula

```
Sales = Orders × AOV
      = Customers × Orders per Customer × AOV
AOV   = Units per Order × Avg Price per Unit
Sales change vs last year = volume effect + price effect
```

Leading metrics, the ones a team can actually move: **Customers, Orders per Customer, Repeat Rate, AOV, Units per Order, Avg Price per Unit.**

### Four points of view

| # | Point of view | What it shows | Why the stakeholder needs it | Formula breakdown |
|---|---|---|---|---|
| 1 | Executive Summary | Company KPIs by year (Sales, Orders, AOV, Profit, Margin, Return Rate) vs last year | Know how the company grows vs last year before going deeper | Sales = Σ 12 months = Σ (Orders × AOV) = Σ (Orders × Units per Order × Avg Price per Unit), each vs last year |
| 2 | Market | Market → country: sales share, growth, margin and return rate vs the company | Pick where sales can be moved, then zoom into the market and its countries | Sales = Σ 7 markets (→ Σ countries); Market Sales = Customers × Orders per Customer × AOV; Repeat Rate = customers with 2+ orders / customers |
| 3 | Sales Rep | Region → rep: sales, growth, margin and repeat rate | Know which reps drive growth and keep customers coming back, to place the sales team | Sales = Σ 13 reps (1 rep per region); Rep Sales = Customers × Orders per Customer × AOV |
| 4 | Product | Category → sub-category → product: growth, profit, margin and returns | Pick categories to grow and spot the ones that hurt the quality of growth | Sales = Σ 3 categories = Σ 17 sub-categories; Sub-Category Sales = Units × Avg Price per Unit; change vs last year = volume effect + price effect |

A fifth page, **Insight & Recommendation**, turns the four views into actions.

---

## 3. Ideate: what goes on each page

Each page holds three levels of information:

- **Very important (Layer 0):** KPI cards vs last year.
- **Important (Layer 1):** the metric broken down by one dimension.
- **Detail (Layer 2):** the metric broken down by two dimensions.

| | Very important | Important | Detail |
|---|---|---|---|
| **Executive Summary** | Is Sales growing, and is it more orders or bigger orders? 8 KPIs vs last year with sparklines: Sales, Orders, AOV, Units per Order, Avg Price per Unit, Profit, Profit Margin, Return Rate | Monthly Sales & Profit (+ margin) · Monthly Orders & AOV | Performance by Region · Which category / segment drives sales? |
| **Market Analysis** | Which markets drive growth, and through which driver? Sales & growth by market · Growth / Margin / Return rate vs company | What drives each market's sales? (Customers, Orders per Customer, AOV, Repeat Rate vs last year) | Top 10 by breakdown (Country / Region / Segment / Sub-Category) · Country check: profit and return rate by country (EU when Market = All) |
| **Sales Representative** | Which reps grow faster than the company and keep margin? Growth × Margin bubble · Sales vs last year | Sales Rep scorecard: Sales, Customers, Orders per Customer, AOV, Repeat, Margin, Return | Monthly sales vs last year (for the selected rep) |
| **Product Analysis** | Which sub-categories drive growth: volume or price? 5 KPIs: Units, Avg Price per Unit, Units per Order, Loss-making products, Return loss | Growth and margin by sub-category · Sales change = volume effect + price effect | Top 15 products (fastest growing / highest sales / biggest loss / most returned) · Return rate vs profit by sub-category |
| **Insight & Recommendation** | 6 findings with the key numbers (2011–2014) | 4 actions, growth first: each with goal, success metric, risk and the leading metric to move | Evidence from pages 1–4 for each action |

**Every page fits one 16:9 screen with no scrolling, and every chart title is the question it answers.** Before presenting, 2–3 key messages are written per page, and each chart is evidence for one of them.

### What could be missed? (checked per page)

- **Executive Summary:** 2011 has no previous year to compare with. A month × metric matrix was dropped so the page fits one screen.
- **Market:** EMEA, Africa and Canada show 0% returns. That is most likely missing return data, not good performance.
- **Sales Rep:** reps are linked to orders through Region (the People table says AMEA, the orders say EMEA). Repeat rate is not the same as customer retention.
- **Product:** there is no discount or cost data, so the reason Tables lose money cannot be proven. The price effect is the average selling price, so it also includes product mix.
- **Recommendations:** targets are proposals for the stakeholder to approve. ROI is not calculated because there is no cost data.

---

## 4. Prototype and review

The dashboard went through five versions. Each was reviewed on information quality, chart choice, layout, colour and labels, and each problem became a fix for the next version.

| Version | What was wrong | Fix |
|---|---|---|
| 1 | Profit was the North Star and Returns was its own view: the dashboard did not match the growth problem. No market overview, no clear sales-rep view, no strategy page | Sales became the North Star with margin and returns as guardrails; market overview with gaps vs the company; a page for the 13 reps |
| 2 | Strategies were not tied to numbers; ROI could not be calculated (no budget or cost data) | Every action tied to "where to grow, what to sell, who does it", and treated as a hypothesis to test |
| 3 | The web prototype and the Power BI file did not match yet | Key numbers checked in Power BI: 2014 Sales $4.30M, 2013 $3.41M, +26.3%, margin 11.7% |
| 4 | Pages were 1,700–2,500 px tall and needed scrolling; no Return Rate card; chart titles were only names; no customer / repeat view per market; no sub-category growth × margin; recommendations copy-pasted and without evidence | Return Rate card, Market / Category slicers, titles as questions, driver table per market, sub-category bubble, recommendations with numbers, goal, success metric and risk |
| 5 | Mentor review: "keep the top seller" was too obvious, the EU recommendation needed its countries, losses and returns, the other core markets had no growth lever, Tables alone was too narrow | Growth formula with 3 layers per view; every page one 16:9 screen; Country check on the Market page; recommendations rewritten growth first (below) |

Design Thinking is a loop: when a page did not answer its question clearly, the work went back to the stakeholder's questions instead of adding more charts.

---

## 5. From insight to recommendation

Each recommendation follows the same shape: **because** (insight) → **the company should** (action) → **to move** (leading metric) → **while watching** (guardrail). Growth actions come first, then optimisation.

**1. GROW: Grow EU first.** Because EU grows fastest of the core markets (+29.6% a year vs +23.9% for the company, +36.8% in 2014) at a higher margin (12.7% vs 11.6%), the company should put extra sales capacity into France, Germany and the UK, led by Copiers and Bookcases, to grow **Customers** and then **Orders per Customer**, while watching EU margin.
- France $858.9K (+34.0% a year); Germany +46.8% and the UK +56.4% in 2014, at 17.1% and 21.2% margin.
- Fix the 5 loss-making countries first: Netherlands -$41.1K, Sweden -$17.5K, Portugal -$8.7K, Ireland -$7.4K (17.0% returns), Denmark -$4.3K. Italy grows fast but earns 6.8% margin with 10.2% returns.

**2. GROW: One lever each in APAC, US and LATAM.** Because these three markets bring 63.7% of sales, each needs its own lever, while keeping margin.
- **APAC:** India: $589.7K, +30.9% a year, 21.9% margin, 2.3% returns. Lever: Customers in India.
- **US:** the slowest core market (+14.9% a year). Copiers grow +79.6% a year at 37.2% margin and Accessories +33.8% at 25.1%. Lever: Units of Copiers & Accessories. Watch: Copiers have a 12.8% return rate.
- **LATAM:** Mexico sells $622.6K at 16.5% margin but with 16.5% returns. Lever: Return Rate in Mexico, from 16.5% to 10% or lower.

**3. OPTIMIZE: Review prices in EMEA.** Because EMEA grows +30.3% a year but earns only 5.4% margin, the company should review discounts and prices on Phones ($114.5K at 2.6% margin), Storage ($98.2K at 3.5%) and Bookcases ($91.7K at 8.7%) before adding volume, to move **Avg Price per Unit**, while watching that growth does not stall.

**4. OPTIMIZE: Fix the lowest-margin sub-categories.** Because Tables lose -$64.1K (-8.5% margin) and Machines earn 7.6% (only 1.8% in the US, shrinking -11.1% a year), the company should raise prices or cut discounts on Tables and review US Machines, to move **Avg Price per Unit**, while watching Tables sales ($757.0K). Supplies (9.3% margin) is the third lowest but only 1.9% of sales, so no action.

![Insight & Recommendation](../src/img/05-insight-recommendation.png)
