# Industrial Company Portfolio Analytics

> **Portfolio Performance Benchmarking, Strategic Segmentation & Management Prioritization**

An end-to-end business analytics project evaluating the performance of **44 industrial companies** across operating margin, revenue growth, and historical quarterly performance. The project combines **Python, SQL, and Power BI** to benchmark companies against portfolio-level performance, classify companies into performance segments, and translate financial metrics into strategic management priorities.

---

## 1. Business Problem

A portfolio containing multiple companies requires more than simply tracking revenue and profitability.

Management needs to understand:

* Which companies are outperforming the portfolio?
* Which companies have strong profitability but weak growth?
* Which companies are growing but generating comparatively weak margins?
* Which companies are underperforming on both dimensions?
* Where should management focus attention first?
* How does an individual company's performance compare with the broader portfolio?

This project addresses these questions by developing a **margin-growth performance framework** that combines company benchmarking, segmentation, ranking, and strategic prioritization.

Rather than presenting financial metrics independently, the analysis connects **operating margin and revenue growth** to create a structured view of company performance.

---

## 2. Project Objectives

The project was designed to:

1. Benchmark operating margin and revenue growth across 44 industrial companies.
2. Compare individual companies against portfolio-level performance benchmarks.
3. Analyze historical quarterly performance to identify differences in company trajectories.
4. Segment companies using a margin-growth performance matrix.
5. Translate performance segments into strategic management priorities.
6. Rank companies based on operating margin.
7. Identify portfolio-level performance extremes and negative-growth companies.
8. Build an interactive Power BI dashboard for management-oriented analysis.

---

## 3. Analytical Framework

The core analytical framework uses two dimensions:

* **Operating Margin** — profitability / operating efficiency
* **Revenue Growth** — growth performance

Companies are classified according to whether their margin and growth are above or below the relevant portfolio benchmark.

### Performance Segments

| Performance Segment       | Margin | Growth | Interpretation                                   | Strategic Priority |
| ------------------------- | ------ | ------ | ------------------------------------------------ | ------------------ |
| High Margin / High Growth | High   | High   | Strong profitability and growth                  | **Protect**        |
| High Margin / Low Growth  | High   | Low    | Profitable but growth constrained                | **Improve Growth** |
| Low Margin / High Growth  | Low    | High   | Growth present but profitability needs attention | **Improve Margin** |
| Low Margin / Low Growth   | Low    | Low    | Weak performance across both dimensions          | **Review**         |

This framework converts two financial indicators into a **management prioritization framework** rather than treating margin and growth as isolated KPIs.

---

## 4. Key Business Questions

The analysis addresses the following questions:

### Portfolio Performance

* What is the overall operating margin and revenue growth profile of the portfolio?
* How is the portfolio distributed across different performance segments?
* Which strategic priorities represent the largest share of the portfolio?

### Company Benchmarking

* Which companies have the strongest operating margins?
* Which companies are growing faster or slower than the portfolio benchmark?
* How does an individual company's performance compare with the portfolio?

### Strategic Prioritization

* Which companies should management prioritize for growth improvement?
* Which companies require margin improvement?
* Which companies combine weak margin and weak growth and therefore warrant further review?
* Which companies represent strong performers that should primarily be protected?

### Historical Performance

* How have margin and growth evolved across the historical periods available in the dataset?
* Are company-level performance differences persistent across multiple observed quarters?

---

## 5. Data

The analysis covers **44 industrial companies** with historical company-level financial performance observations.

### Core Variables

| Variable            | Purpose                            |
| ------------------- | ---------------------------------- |
| Company Name        | Company-level identification       |
| Operating Margin    | Measures operating profitability   |
| Revenue Growth      | Measures growth performance        |
| Quarter / Period    | Tracks historical performance      |
| Performance Segment | Margin-growth classification       |
| Strategic Priority  | Management-oriented classification |

**Dataset source:** `[ADD ORIGINAL DATASET SOURCE HERE]`

**Time period:** `[ADD ACTUAL PERIOD HERE]`

**Important:** The raw dataset is not included in this repository unless redistribution is permitted. The `data/README.md` file documents the source and retrieval information.

---

## 6. Methodology

### Step 1 — Data Preparation

The financial performance data was prepared for company-level analysis by:

* Reviewing the dataset structure and variables.
* Checking company-level observations.
* Preparing margin, growth, and time-period fields for analysis.
* Structuring the data for downstream SQL and Power BI analysis.

### Step 2 — Exploratory Analysis

Python was used to examine:

* Company-level distributions.
* Operating margin patterns.
* Revenue growth patterns.
* Historical observations.
* Potential outliers and unusual values.
* Relationships between profitability and growth.

The objective was to understand the structure of the portfolio before building the management framework.

### Step 3 — SQL Analysis

SQL was used to perform structured company-level analysis, including:

* Aggregation of company performance metrics.
* Portfolio-level benchmarking.
* Company ranking.
* Performance classification.
* Growth and margin comparisons.
* Historical-period analysis.

The SQL layer provides a reproducible analytical workflow between the underlying data and the Power BI reporting layer.

### Step 4 — Performance Segmentation

Companies were classified using the relationship between operating margin and revenue growth.

Each company was assigned to one of four performance segments:

**Protect → Improve Growth → Improve Margin → Review**

This creates a direct bridge between financial performance and management action.

### Step 5 — Portfolio Benchmarking

Individual company performance was compared against portfolio-level benchmarks.

For a selected company, the dashboard provides:

* Company operating margin
* Portfolio operating margin benchmark
* Company revenue growth
* Portfolio revenue growth benchmark
* Strategic priority
* Historical performance context

This allows the analysis to answer not only **"How is the company performing?"** but also **"How is it performing relative to its peers?"**

### Step 6 — Power BI Dashboard

Power BI was used to convert the analytical outputs into an interactive management dashboard.

The dashboard contains three analytical pages.

---

# 7. Power BI Dashboard

## Page 1 — Industrial Company Performance Overview

The first page provides a portfolio-level overview.

### Components

**Portfolio KPIs**

* Overall portfolio performance indicators.

**Performance Mix**

* Distribution of companies across the four performance segments.

**Strategic Priority Mix**

* Distribution of companies across Protect, Improve Growth, Improve Margin, and Review.

**Historical Margin & Growth Trend**

* Tracks the portfolio's operating margin and revenue growth across the available periods.

**Interactive Slicers**

* Allow the portfolio view to be filtered by relevant performance and strategic-priority categories.

### Purpose

This page answers:

> **What does the overall portfolio look like, and where are the major performance concentrations?**

---

## Page 2 — Company Performance & Strategic Priorities

The second page provides a company-level diagnostic view.

A company can be selected interactively to evaluate its performance against portfolio benchmarks.

### Components

**Company Selection**

* Interactive company selector.

**Company KPIs**

* Operating margin.
* Revenue growth.
* Historical quarters observed.
* Strategic priority.

**Operating Margin vs Portfolio**

* Compares the selected company's margin with the portfolio benchmark.

**Revenue Growth vs Portfolio**

* Compares the selected company's growth with the portfolio benchmark.

### Purpose

This page answers:

> **How does a specific company perform relative to the broader portfolio, and what strategic priority does its position imply?**

---

## Page 3 — Strategic Company Ranking

The third page shifts from diagnosis to portfolio prioritization.

### Components

**Top 15 Companies by Operating Margin**

* Ranks the strongest companies based on operating profitability.

**Portfolio Insight Cards**

* Highest Margin Company.
* Highest Growth Company.
* Lowest Margin Company.
* Negative Growth Companies.

**Management Focus Companies**

* Provides company-level detail including performance classification, strategic priority, margin, growth, and observed quarters.

### Purpose

This page answers:

> **Which companies stand out, and where should management focus attention?**

---

# 8. Technical Implementation

## Python

Python was used for:

* Data loading.
* Data inspection.
* Data cleaning and preparation.
* Exploratory analysis.
* Metric validation.
* Analytical visualization.

### Libraries

* Pandas
* NumPy
* Matplotlib

---

## SQL

SQL was used as the structured analytical layer for:

* Company-level aggregations.
* Benchmark calculations.
* Ranking.
* Performance segmentation.
* Historical analysis.

The SQL scripts are provided separately in the `sql/` directory so that the analytical logic can be reviewed independently of the Power BI dashboard.

---

## Power BI

Power BI was used for:

* Data modeling.
* Interactive filtering.
* KPI development.
* Comparative analysis.
* Performance segmentation.
* Strategic prioritization.
* Management-focused visualization.

### DAX

DAX measures were developed for calculated performance metrics and dynamic portfolio-level comparisons used throughout the dashboard.

---

# 9. Key Insights

> **This section will be populated only with validated numerical findings from the final analysis.**

Examples of the type of insight reported:

* Distribution of companies across the four performance segments.
* Share of companies assigned to each strategic priority.
* Highest and lowest operating-margin performers.
* Companies exhibiting negative revenue growth.
* Difference between selected-company performance and portfolio benchmarks.

No financial savings, causal effects, or business outcomes are claimed unless directly calculated and supported by the underlying analysis.

---

# 10. Management Interpretation

The analytical framework translates financial performance into four broad management responses:

### Protect

Companies demonstrating both strong margin and strong growth represent businesses where the priority is to sustain performance and protect existing competitive advantages.

### Improve Growth

Companies with strong margins but comparatively weak growth may require investigation into growth constraints, market expansion opportunities, customer acquisition, or product/category performance.

### Improve Margin

Companies demonstrating growth but weaker profitability may require investigation into cost structure, pricing, operational efficiency, or margin leakage.

### Review

Companies with both weak margin and weak growth warrant deeper diagnostic review to determine whether the issue is structural, temporary, market-driven, or company-specific.

These classifications are **screening priorities**, not final investment or management decisions. Further company-level investigation would be required before taking action.

---

# 11. Limitations

Several limitations should be considered when interpreting the analysis:

* The analysis is primarily a **portfolio benchmarking and screening framework**, not a causal financial model.
* Margin and growth relationships do not establish why a company is performing differently.
* Strategic priorities are analytical classifications and should not be interpreted as definitive management recommendations.
* Company performance may be affected by factors not captured in the dataset, including market conditions, acquisitions, business mix, capital structure, and company-specific events.
* Historical performance does not necessarily predict future performance.
* Comparability across companies may be affected by differences in accounting treatment, business models, and reporting practices.

---

# 12. Repository Structure

```text
industrial-company-portfolio-analytics/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── 01_industrial_company_analysis.ipynb
│
├── sql/
│   └── industrial_company_analysis.sql
│
├── powerbi/
│   └── industrial_company_portfolio.pbix
│
├── images/
│   ├── page_1_portfolio_overview.png
│   ├── page_2_company_analysis.png
│   └── page_3_strategic_ranking.png
│
├── README.md
└── .gitignore
```

---

# 13. Dashboard Preview

## Portfolio Overview

![Portfolio Overview](images/page_1_portfolio_overview.png)

## Company Performance & Strategic Priorities

![Company Analysis](images/page_2_company_analysis.png)

## Strategic Company Ranking

![Strategic Ranking](images/page_3_strategic_ranking.png)

---

# 14. Reproducibility

To reproduce the analysis:

1. Obtain the original dataset from the source documented in `data/README.md`.
2. Place the required data files in the appropriate local directory.
3. Run the Python notebook in `notebooks/`.
4. Execute the SQL analysis in `sql/`.
5. Open the Power BI file in `powerbi/`.
6. Refresh the data connections if required.
7. Interact with the dashboard pages using the available filters and company selection.

Paths and data-source configurations may need to be updated for the local environment.

---

# 15. Skills Demonstrated

### Business Analytics

* Portfolio benchmarking
* Performance segmentation
* Strategic prioritization
* Peer comparison
* Management-focused analysis

### Data Analytics

* Data cleaning
* Exploratory analysis
* Feature preparation
* Metric validation
* Historical performance analysis

### Technical

* Python
* Pandas
* NumPy
* SQL
* Power BI
* DAX
* Data modeling
* Data visualization

---

# 16. Project Outcome

The project converts company-level financial performance data into a structured **portfolio decision-support framework**.

Rather than presenting isolated financial KPIs, the analysis connects:

**Financial Metrics → Benchmarking → Performance Segmentation → Strategic Priority → Management Focus**

This provides a repeatable framework for screening a portfolio of companies and identifying where deeper business investigation may be warranted.

---

## Author

**Gargi Golesar**
M.Tech, Biomedical Engineering — IIT Bombay


