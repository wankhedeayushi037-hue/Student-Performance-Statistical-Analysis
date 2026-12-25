# Student-Performance-Statistical-Analysis
Comprehensive student performance analysis using Python, descriptive and inferential statistics, hypothesis testing, statistical visualization and effect size analysis.
# Student Performance Statistical Analysis

## Project Overview

A comprehensive statistical analysis of student academic performance using Python, descriptive statistics, inferential statistics, hypothesis testing and statistical visualization.

This project examines academic, demographic and behavioral factors associated with student performance while evaluating statistical significance and practical effect sizes.

## Project Objectives

- Explore student academic performance and grade distributions.
- Analyze central tendency, variability and statistical relationships.
- Estimate population parameters using confidence intervals.
- Evaluate statistical hypotheses using parametric and non-parametric tests.
- Measure the magnitude of statistical differences and associations.
- Generate evidence-based educational insights and recommendations.

## Dataset Overview

| Parameter | Details |
|---|---:|
| Student Records | 649 |
| Original Variables | 24 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Schools | 2 |
| Average Final Grade | 11.906 |
| Median Final Grade | 12.00 |
| Standard Deviation | 3.23 |

The dataset includes demographic information, academic grades, study time, attendance, internet access and other educational variables.

## Tools and Technologies

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Project Modules

### Module 1: Descriptive Statistics

- Data understanding and quality assessment
- Measures of central tendency
- Measures of dispersion and variability
- Frequency and relative frequency distributions
- Cumulative frequency distributions
- Contingency tables
- Covariance and correlation
- Statistical and illustrative probability distributions
- Percentiles, quartiles and interquartile range
- Central Limit Theorem
- Skewness and kurtosis
- Statistical visualizations and analytical insights

### Module 2: Inferential Statistics and Hypothesis Testing

- 95% Confidence Interval
- Shapiro-Wilk Normality Test
- Q-Q Plot
- One Sample T-Test
- Welch's Independent Sample T-Test
- Paired Sample T-Test
- Levene's Test
- One-Way ANOVA
- Tukey HSD Post-Hoc Test
- Chi-Square Test of Independence
- Mann-Whitney U Test
- Kruskal-Wallis Test
- Pearson Correlation Significance
- Spearman Rank Correlation
- Effect Size Analysis

## Hypothesis Testing Results

| Statistical Test | P-value | Decision |
|---|---:|---|
| Shapiro-Wilk Test | 2.416e-17 | Reject H0 |
| One Sample T-Test | 5.068e-44 | Reject H0 |
| Independent T-Test | 0.001125 | Reject H0 |
| Paired T-Test | 3.451e-12 | Reject H0 |
| Levene's Test | 0.380358 | Fail to reject H0 |
| One-Way ANOVA | 5.706e-10 | Reject H0 |
| Chi-Square Test | 0.006713 | Reject H0 |
| Mann-Whitney U Test | 0.000632 | Reject H0 |
| Kruskal-Wallis Test | 6.842e-11 | Reject H0 |
| Pearson Correlation | 0.019896 | Reject H0 |
| Spearman Correlation | 0.00004992 | Reject H0 |

Individual tests were evaluated at a significance level of 0.05. No overall multiple-testing correction was applied.

## Effect Size Analysis

| Measure | Value | Interpretation |
|---|---:|---|
| Cohen's d | 0.2643 | Small Effect |
| Eta Squared | 0.0688 | Medium Effect |
| Cramer's V | 0.1242 | Small Association |

Effect size interpretations are based on conventional guidelines and provide additional context beyond statistical significance.

## Key Statistical Findings

- The average final grade is 11.906, with a 95% confidence interval of 11.657 to 12.155.
- Approximately 64.41% of students belong to the medium academic performance category.
- Previous assessment grades show strong positive correlations with final grades.
- Female students record higher average final grades, although the standardized difference is small.
- Average academic performance increased by 0.5069 marks from the first to the final assessment.
- Study-time groups account for approximately 6.88% of observed final grade variation.
- Tukey HSD identifies four statistically significant pairwise study-time group comparisons, subject to test assumptions.
- Internet access has a statistically significant but small association with academic performance categories.
- Absences show weak negative correlations with final academic grades.

## Statistical Visualizations

- Histograms
- Box Plots
- Bar Charts
- Line Charts
- Scatter Plots
- Regression Plots
- Q-Q Plots
- Confidence Interval Plots
- Stacked Bar Charts
- Correlation Visualizations
- Probability Distribution Charts

## Recommendations

- Encourage consistent and structured study habits.
- Monitor student progress across academic assessments.
- Evaluate opportunities to improve access to educational resources.
- Monitor attendance alongside other academic indicators.
- Consider both statistical significance and effect sizes when interpreting results.

## Repository Structure

    Student-Performance-Statistical-Analysis/
    ├── 01_Descriptive_Statistics.ipynb
    ├── 02_Inferential_Statistics.ipynb
    ├── STUDENT.csv
    ├── requirements.txt
    ├── README.md
    └── .gitignore

## How to Run the Project

1. Clone or download the repository.
2. Install the required Python libraries:

       pip install -r requirements.txt

3. Launch Jupyter Notebook:

       jupyter notebook

4. Open and execute the descriptive statistics notebook.
5. Open and execute the inferential statistics notebook.

## Project Limitations

- The dataset contains observations from two schools.
- Observational analysis does not establish causation.
- Some statistical assumptions are not fully satisfied.
- Independence of observations cannot be fully established.
- Multiple tests were conducted without an overall multiple-testing correction.
- Findings may not be generalizable to all student populations.

## Conclusion

This project demonstrates practical expertise in descriptive statistics, inferential statistics, hypothesis testing, statistical visualization and analytical interpretation.

The findings highlight the importance of evaluating both statistical significance and practical magnitude when supporting evidence-based educational decisions.

## Author

**Ayushi Shyam Wankhede**

MCA - Artificial Intelligence & Machine Learning

Data Analytics | Python | Statistics | Hypothesis Testing | Data Visualization
