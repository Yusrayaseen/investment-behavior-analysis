# Investment Behavior Analysis with Python and Power BI

Cleaning a small investor survey (40 responses, 24 attributes) with pandas and exploring it through two interactive Power BI dashboards.

Programming for Artificial Intelligence Lab (AIL-202), Bahria University, Karachi Campus.

## Dashboards

### Gender-Based Financial Analysis

![Gender-based dashboard](images/gender_dashboard.jpg)

A gender selector (All, Female, Male) updates the measures. The page covers total investors, average age, stock market participation, age groups, information sources, preferred investment avenues, purpose against objective, and expected return against investment duration.

### Investment Avenues and Objective Analysis

![Investment avenues dashboard](images/avenues_dashboard.jpg)

Slicers filter by investment objective and duration (the screenshot shows the 3-5 years filter). The page covers avenue preferences, objectives, investment factors and gold preference ranking.

## Key Findings

| Measure | Result |
|---|---|
| Respondents | 40 (25 male, 15 female) |
| Average age | 27.8 years (range 21 to 35) |
| Stock market participation | 87.5% (male 96%, female 73%) |
| Most preferred avenue | Mutual funds (18), then equity (10), fixed deposits (9), public provident fund (3) |
| Main objective | Capital appreciation (26), then growth (11), income (3) |
| Expected return | 20%-30% for 32 of 40 |
| Top information source | Financial consultants (16), then newspapers and magazines (14) |

The sample is small, so these results describe this survey only and should not be generalised.

## Data Preparation

Done in `pai_project_preprocess.ipynb`:

1. Inspected column types and checked for duplicates (none found).
2. Renamed the long survey questions to short column names.
3. Converted text values to lowercase.
4. Encoded the Yes/No columns `invest_in_avenues` and `stock_market` as 1/0.
5. Exported the result to `cleanedd_data.csv`.

## Power BI Techniques

- DAX measures using `CALCULATE`, `SWITCH` and `SELECTEDVALUE` for gender-aware figures
- Measures that convert text ranges (duration, expected return) to numbers
- Slicers, cards, bar, column, pie, donut, scatter and treemap visuals

## Tools

Python, pandas, Jupyter Notebook, Power BI Desktop, DAX

## Repository Structure

```text
├── pai_project_preprocess.ipynb
├── cleanedd_data.csv
├── dashboards/
│   ├── gender_based_report.pbix
│   └── investment_avenues_analysis.pbix
├── images/
├── report.pdf
└── README.md
```

## How to Use

Open either `.pbix` file in Power BI Desktop to explore the dashboards.

The notebook is included to show the cleaning steps. The raw survey file (`Original_data.csv`) is not part of this repository and the notebook reads it from a local path, so it will not run as is.

## Team

Muhammad Waqar Azeem, Yusra Yaseen, Maira Muqadas
