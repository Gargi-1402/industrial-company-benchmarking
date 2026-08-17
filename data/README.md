# Dataset Documentation

## Dataset Overview

The dataset contains historical financial performance observations for **44 industrial companies**.

The analysis uses company-level financial metrics to evaluate:

- Operating profitability
- Revenue growth
- Historical performance
- Margin-growth positioning
- Strategic management priorities

The dataset contains approximately **836 company-quarter observations** across the companies and available historical periods.

## Key Variables

| Variable | Description |
|---|---|
| Company | Industrial company identifier |
| Operating Margin | Measure of operating profitability |
| Revenue Growth | Measure of top-line growth |
| Quarter / Period | Historical reporting period |

Additional derived variables were created during analysis:

| Derived Variable | Purpose |
|---|---|
| Performance | Classifies companies using margin-growth positioning |
| Strategic Priority | Converts performance classification into a management priority |

## Analytical Use

The dataset supports the following analyses:

1. Company-level operating margin analysis.
2. Revenue growth analysis.
3. Portfolio-level benchmarking.
4. Historical margin and growth trends.
5. Margin-growth performance segmentation.
6. Strategic priority classification.
7. Company ranking by operating margin.
8. Identification of negative-growth companies.

## Data Preparation

The data was prepared for analysis using Python.

The workflow included:

- Data loading and inspection
- Data-type validation
- Data cleaning and preparation
- Company-level metric analysis
- Historical-period analysis
- Creation of derived performance classifications
- Preparation of analytical outputs for Power BI

## Data Source

**Original dataset source:**  
`[ADD ORIGINAL SOURCE HERE]`

The raw dataset is not included in this repository.

## Dataset Coverage

- **Companies:** 44
- **Approximate company-period observations:** 836
- **Primary financial metrics:** Operating Margin and Revenue Growth
- **Time dimension:** Historical quarterly observations

## Important Note

The strategic classifications used in the project are analytical classifications based on relative company performance. They should not be interpreted as definitive management recommendations or investment advice.
