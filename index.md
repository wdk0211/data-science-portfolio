# Wu Qi | Data Science Portfolio

## About Me

I am Wu Qi, a student in CISC7204 Data Science and Data Visualization at the University of Macau. I am interested in making data analyses easy to audit, reproduce, and explain.

**Technical skills:** Python, pandas, Jupyter Notebook, data cleaning and validation, and exploratory data visualization.

## Featured project

**Macao Housing Prices and Resident Earnings**  
Class K, Team 04 | Completed

### Research question

How did Macao residential property prices change relative to residents’ earnings? Do past changes in earnings improve one-quarter-ahead forecasts of housing price changes?

### My contribution

I helped align the housing-price and resident-earnings series by quarter and check for gaps and duplicate quarters. The main dataset has 52 consecutive quarters from 2013 Q1 through 2025 Q4. I worked with Zhu Lingjing on the quarterly price-change heatmap and explained our regional comparisons and model fit during the group Q&A.

### Visualization and findings

![Heatmap of quarterly residential housing price changes in Macao from 2013 through 2025](02_price_heatmap.png)

*Source: Macao Statistics and Census Service (DSEC). Analysis and visualization: Team 04. Values are in log percentage points.*

**How to read the heatmap.** Each cell shows the change from the previous quarter in log percentage points, calculated as 100 × ln(current index / previous index). The 29.1% decline below is the percentage change from the 2018 Q3 peak to 2025 Q4.

The heatmap shows negative price changes in all four quarters of 2022 and 2024. The blank opening quarter has no previous observation to compare with. As an audit example, 2013 Q2 shows **+8.4 log percentage points**. In a separate comparison, the price index fell **29.1%** from its observed 2018 Q3 peak to 2025 Q4, while median monthly earnings were **MOP 20,000** at both endpoints.

### Limitation

The series measure aggregate nominal prices and median employment earnings. They cannot establish causality or measure what an individual household can afford. A short review of the methods, input data, and steps for reproducing the analysis is available in the project repository.

[Team 04 project repository, including the README and Notebook](https://github.com/OscarCarranzaFeynman/cisc7204-class-k-team04-quarterly-project)
