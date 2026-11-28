# Early-Stage Diabetes Symptom Analysis
### A Multi-Method Statistical and Machine Learning Evaluation

An end-to-end data analysis project exploring an early-stage diabetes symptom dataset through statistical testing, supervised machine learning, unsupervised clustering, and association rule mining.

**Author:** Rafiqul Islam Rayhan  
**Project Type:** Final Semester Project – Data Analysis  
**Dataset Size:** 520 records (251 unique records after deduplication)

---

## Project Overview

This project investigates relationships between clinical symptoms and diabetes classification using multiple statistical and machine learning approaches.

The analysis focuses on identifying important symptom patterns, evaluating predictive models, examining gender-based differences, and understanding how duplicate records can distort model performance.

Rather than relying on a single algorithm, the project applies five analytical methods to explore different aspects of the dataset.

## Objectives

- Explore statistical associations between individual symptoms and diabetes classification.
- Evaluate the predictive contribution of symptoms using machine learning.
- Identify and measure the impact of duplicate records and data leakage.
- Compare symptom patterns across male and female subgroups.
- Discover symptom clusters and co-occurrence patterns.
- Interpret model limitations and evaluate performance beyond accuracy.

## Dataset Description

The original dataset contains **520 observations**, with:

- 320 Positive cases
- 200 Negative cases
- 14 binary clinical symptoms
- Age and Gender as demographic variables
- Diabetes Classification as the target variable

### Data Quality Audit

A duplicate-record audit identified:

- 269 duplicate occurrences.
- 51.73% duplicate rate in the original dataset.
- 251 unique records after deduplication.

This issue was particularly important because duplicate records appearing in both training and testing sets can artificially inflate model performance.

## Methodologies

Five major analytical approaches were applied:

### 1. Chi-Square Test of Independence
- Examined associations between individual categorical predictors and diabetes classification.
- Used Cramér's V to measure association strength.
- Applied Bonferroni correction to account for multiple hypothesis testing.

### 2. Logistic Regression
- Evaluated the independent contribution of predictors.
- Examined coefficients, odds ratios, confidence intervals, and statistical significance.
- Investigated potential quasi-separation and estimation issues.

### 3. Decision Tree Classification
- Applied Gini impurity for classification.
- Compared conventional random splitting with leakage-prevented group-based splitting.
- Evaluated model performance using confusion matrices, precision, recall, and F1-score.
- Conducted gender-stratified classification.

### 4. K-Means Clustering
- Applied K-Means (K = 2) to binary symptom features.
- Evaluated cluster separation using the Hamming-distance Silhouette Score.
- Compared original, deduplicated, and gender-stratified datasets.

### 5. Apriori Association Rule Mining
- Identified frequently co-occurring symptoms.
- Evaluated association rules using Support, Confidence, and Lift.
- Compared symptom co-occurrence patterns between male and female groups.

## Key Findings

### Data Integrity and Leakage
- 51.73% of the original records were duplicates.
- Decision Tree accuracy decreased from **95.19% to 82.73%** when duplicate leakage was prevented.
- The experiment demonstrated how repeated records can lead to overly optimistic evaluation results.

### Important Predictors
- Polyuria and Polydipsia showed the strongest independent associations with diabetes classification.
- In the deduplicated Logistic Regression model, Polydipsia had an odds ratio of 24.04, while Polyuria had an odds ratio of 20.10.

### Gender-Stratified Analysis
- Logistic Regression encountered a singular design matrix error in the female subset due to severe class imbalance and quasi-complete separation.
- The female Decision Tree achieved 78.95% accuracy but 0% negative-class recall, demonstrating the accuracy paradox.

### Clustering and Association Patterns
- K-Means identified differences in symptom patterns across gender groups.
- Apriori analysis highlighted secondary co-occurrence patterns involving Visual Blurring, Delayed Healing, and other symptoms.
- Some female symptom associations involving Irritability and Visual Blurring reached a Lift of up to 3.94.

## Project Structure

The repository is organized to keep the analysis, report, and dataset accessible:

```text
diabetes-symptom-data-analysis/
│
├── dataset/
│   └── diabetes_symptoms.csv
│
├── notebooks/
│   └── diabetes_analysis.ipynb
│
├── reports/
│   └── Comprehensive_Data_Analysis_Report.pdf
│
├── requirements.txt
│
└── README.md
```

*Adjust the filenames and folders to match the files actually included in the repository.*

## Technologies and Concepts

- Python
- Statistical Data Analysis
- Data Cleaning and Preprocessing
- Hypothesis Testing
- Logistic Regression
- Decision Tree Classification
- K-Means Clustering
- Apriori Association Rule Mining
- Model Evaluation
- Data Leakage Detection
- Data Visualization

## Limitations and Ethical Considerations

This project is intended for academic and analytical evaluation.

The dataset contains a limited number of unique observations and exhibits substantial class imbalance, particularly in the female subgroup. These limitations affect model reliability and generalizability.

**The findings must not be interpreted as clinical diagnostic criteria or evidence of biological causation.** The models are exploratory and are not intended for real-world medical diagnosis.

## Project Report

The detailed project report includes:

- Dataset exploration and preprocessing
- Statistical test results
- Logistic Regression analysis
- Decision Tree structures and evaluation
- K-Means clustering visualizations
- Apriori association rules
- Cross-method comparison
- Limitations and conclusions

See the `reports/` directory for the complete report.

---

**Academic Project | Data Analysis | Statistical Learning | Machine Learning**
