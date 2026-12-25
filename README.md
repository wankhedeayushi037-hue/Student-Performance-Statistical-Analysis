# Student Performance Analysis Using Python & Statistics

## Project Overview

This project analyzes student academic performance using
Exploratory Data Analysis (EDA), Descriptive Statistics,
Inferential Statistics, Hypothesis Testing, and Data Visualization.

The objective is to identify patterns and statistical associations
between academic performance and factors such as study time,
attendance, gender, internet access, family background,
and student lifestyle.

## Project Objectives

- Understand student demographic and academic characteristics.
- Perform data cleaning, preprocessing, and validation.
- Analyze student performance across assessment periods.
- Examine study habits, attendance, and lifestyle patterns.
- Apply descriptive and inferential statistical techniques.
- Perform parametric and non-parametric hypothesis testing.
- Measure statistical significance and practical effect sizes.
- Generate actionable insights for educational decision-making.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- SciPy
- Jupyter Notebook

## Dataset Description

The student performance datasets contain information related to:

- Student demographics
- Family background
- Parental education and occupation
- Weekly study time
- School attendance and absences
- Internet access
- Student lifestyle
- Academic grades (G1, G2, and G3)

### Dataset Information

| Dataset | Records | Purpose |
|---|---:|---|
| STUDENT.csv | 649 | Descriptive and Inferential Statistics |
| STUDENT_EDA.csv | 649 | Exploratory Data Analysis |
| Cleaned EDA Dataset | 648 | EDA after missing value removal |

One record containing a missing study-time value was removed
during exploratory data analysis. Therefore, EDA and statistical
analysis results may differ slightly.

## Project Structure

```text
Student-Performance-Analysis/
├── 00_Exploratory_Data_Analysis.ipynb
├── 01_Descriptive_Statistics.ipynb
├── 02_Inferential_Statistics.ipynb
├── STUDENT.csv
├── STUDENT_EDA.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## 1. Exploratory Data Analysis

The EDA module focuses on understanding student characteristics,
identifying academic performance patterns, and evaluating
relationships between different student attributes.

### Analysis Performed

- Dataset understanding and data quality assessment
- Missing value and duplicate analysis
- Student demographic analysis
- Family background analysis
- Student lifestyle analysis
- Academic performance analysis
- Study time and attendance analysis
- Performance categorization
- Pass and failure rate analysis
- Key performance indicator analysis

### Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Students After Cleaning | 648 |
| Average Final Grade | 11.90 |
| Median Final Grade | 12.00 |
| Passed Students | 548 |
| Failed Students | 100 |
| Pass Rate | 84.57% |
| Failure Rate | 15.43% |

### Key EDA Findings

- Students studying 5–10 hours per week recorded the
  highest average final grade of 13.21.
- Students studying less than 2 hours per week recorded
  the lowest average final grade of 10.84.
- Absences showed a very weak negative correlation
  of -0.0903 with final grades.
- Average academic grades increased across the three
  assessment periods.

## 2. Descriptive Statistics

Descriptive statistics were used to summarize numerical
variables and understand the distribution of academic performance.

### Statistical Techniques

- Mean, Median, and Mode
- Minimum and Maximum
- Range
- Variance
- Standard Deviation
- Quartiles
- Interquartile Range (IQR)
- Skewness
- Kurtosis
- Outlier Analysis
- Correlation Analysis
- Frequency Distribution

### Key Findings

- The average final grade was approximately 11.91.
- The median final grade was 12.00.
- The first quartile (Q1) was 10.00.
- The third quartile (Q3) was 14.00.
- The interquartile range was 4.00.

## 3. Inferential Statistics and Hypothesis Testing

Inferential statistical techniques were applied to evaluate
statistical relationships and differences between student groups.

### Statistical Tests Performed

| Statistical Test | Purpose |
|---|---|
| Shapiro-Wilk Test | Normality assessment |
| One-Sample T-Test | Comparison with a benchmark mean |
| Independent T-Test | Comparison between independent groups |
| Paired T-Test | Comparison between assessment periods |
| Levene's Test | Equality of variances |
| One-Way ANOVA | Comparison across study-time groups |
| Chi-Square Test | Association between categorical variables |
| Mann-Whitney U Test | Non-parametric comparison of two groups |
| Kruskal-Wallis Test | Non-parametric comparison of multiple groups |
| Pearson Correlation | Linear relationship assessment |
| Spearman Correlation | Rank-based relationship assessment |

### Confidence Interval Analysis

| Metric | Result |
|---|---:|
| Sample Mean | 11.906 |
| Standard Error | 0.1268 |
| 95% Confidence Interval | 11.657–12.155 |

### Major Statistical Findings

- Final grades showed a statistically significant departure
  from normality.
- The average final grade was significantly higher than
  the benchmark grade of 10.
- Academic performance differed significantly between
  male and female students.
- Final assessment grades were significantly different
  from first-period assessment grades.
- Significant differences were observed across
  weekly study-time groups.
- Internet access and performance categories showed
  a statistically significant association.
- Absences demonstrated a weak negative relationship
  with final academic grades.

Statistical significance was evaluated at the 0.05
significance level. Reported p-values are unadjusted for
multiple comparisons.

## 4. Effect Size Analysis

Effect size measures were calculated to evaluate the
practical magnitude of observed statistical relationships.

| Effect Size Measure | Value | Interpretation |
|---|---:|---|
| Cohen's d | 0.2643 | Small Effect |
| Eta Squared | 0.0688 | Medium Effect |
| Cramer's V | 0.1242 | Small Association |

Effect size analysis complements hypothesis testing by
demonstrating that statistical significance does not
necessarily imply a large practical effect.

## Data Visualizations

The project includes visualizations such as:

- Bar Charts
- Histograms
- Box Plots
- Scatter Plots
- Line Charts
- Correlation Heatmaps
- Q-Q Plots
- Confidence Interval Plots
- Regression Plots

## Recommendations

- Provide additional academic support to low-performing students.
- Encourage consistent and structured study habits.
- Monitor student attendance and academic progress regularly.
- Identify students at academic risk using early assessment results.
- Provide personalized guidance based on student performance.
- Consider multiple factors when evaluating academic outcomes.

## Project Limitations

- Findings are limited to the available student datasets.
- One incomplete record was removed during EDA.
- The findings may not represent the wider student population.
- Some statistical tests depend on distributional
  and independence assumptions.
- Multiple hypothesis tests increase the possibility
  of false-positive findings.
- Correlation and statistical association do not establish
  a causal relationship.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook.

```bash
jupyter notebook
```

4. Execute the notebooks in the following order:

   - 00_Exploratory_Data_Analysis.ipynb
   - 01_Descriptive_Statistics.ipynb
   - 02_Inferential_Statistics.ipynb

5. Keep the CSV datasets in the same directory as the notebooks.

## Conclusion

This project demonstrates a comprehensive data analytics
workflow combining exploratory data analysis, descriptive
statistics, inferential statistics, hypothesis testing,
effect size analysis, and data visualization.

The analysis provides insights into student academic
performance and highlights how statistical techniques can
support evidence-based educational decision-making.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Statistical Analysis
- Hypothesis Testing
- Data Visualization
- Statistical Interpretation
- Analytical Thinking
- Insight Generation
- Technical Documentation

## Author

**Ayushi Shyam Wankhede**

Data Analyst | MCA (Artificial Intelligence & Machine Learning)

[GitHub Profile](https://github.com/wankhedeayushi037-hue)
