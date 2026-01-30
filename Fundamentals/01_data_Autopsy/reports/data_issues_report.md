## step 1: Dataset Overview

- Number of rows: 1470
- Number of columns: 35
- Initial observations: 
  - Dataset contains no missing values
  - mix of numerical and categorical features
  - Appears to be employee-level HR data

## Step 2: Statistical Summary (df.describe)

Key findings:
- All numerical columns have complete data (no missing values).
- `EmployeeCount` is a constant column (value = 1 for all rows) and carries no predictive information.
- `EmployeeNumber` appears to be a unique identifier and may introduce data leakage if used in modeling.
- Age and distance-related features show realistic ranges.
- Several integer columns represent ordinal categories rather than true numeric quantities.

## Step 3: Categorical Feature Analysis

Observations:
- Attrition is a binary target variable.
- Most categorical features have low to medium cardinality and are suitable for encoding.
- `Over18` contains only a single value and provides no predictive information.
- `JobRole` has relatively high cardinality and may increase model complexity.
- Gender and marital status are sensitive attributes and require ethical consideration.

## Step 4: Target Variable Distribution

Attrition is significantly imbalanced:
- No: 1233 employees (~84%)
- Yes: 237 employees (~16%)

This indicates a strong class imbalance. Accuracy alone would be a misleading metric, and special care will be required during model evaluation to ensure meaningful predictions for employee attrition.

## Step 5: Missing Values Check

No missing values were found across any of the 35 features.  
The dataset is fully complete, requiring no imputation or row removal.

While this simplifies preprocessing, it also suggests the dataset has been pre-cleaned and may not fully reflect real-world HR data conditions.

## Step 6: Constant & Identifier Features

The following columns were identified as non-informative:

- EmployeeCount: Constant value across all rows
- Over18: Constant value across all rows
- EmployeeNumber: Unique identifier for each employee

These features provide no predictive value and pose a data leakage risk. They will be removed before modeling.

## Step 7: Target Relationship Check (OverTime)

OverTime shows a strong relationship with employee attrition.

- 53.6% of employees who left worked overtime
- Only 23.4% of employees who stayed worked overtime

This feature is not a leakage risk and is retained due to strong predictive and business relevance.

## Step 8: Feature–Target Relationship Analysis

### JobLevel
Lower job levels show significantly higher attrition. Over 60% of employees who left were at JobLevel 1.

### JobSatisfaction
Employees with lower job satisfaction are more likely to leave, indicating a strong behavioral signal.

### MonthlyIncome
MonthlyIncome will be analyzed after binning due to its continuous nature.

### MonthlyIncome
Monthly income shows a strong inverse relationship with attrition. 
Employees in the lowest income quantile account for ~39% of attrition, 
while only ~11% of attrition comes from the highest income group. 
This feature is causal, explainable, and safe to retain.

## Final Dataset Freeze

The dataset was cleaned and finalized after exploratory validation.
The following columns were removed due to lack of predictive value:
- EmployeeNumber (identifier)
- EmployeeCount (constant)
- Over18 (constant)

The cleaned dataset contains 1470 rows and 32 features and is saved for downstream modeling.

## Phase A2: Numerical Feature Behavior Analysis

In this phase, we compare numerical feature behavior between employees
who left the organization and those who stayed.

The goal is to identify features with meaningful distribution shifts
that may act as strong drivers of employee attrition.

## Step 6: Categorical Risk Profiling

### Key Observations:
- Employees working overtime show a significantly higher attrition rate,
  indicating workload stress as a strong attrition driver.
- Certain job roles exhibit disproportionately high attrition,
  suggesting role-specific dissatisfaction or pressure.
- Business travel frequency appears to correlate with attrition,
  with frequent travelers showing elevated risk.
- Gender and marital status were analyzed cautiously due to ethical
  and fairness considerations.

## Phase A3: Categorical Risk Profiling – Key Insights

- Employees working overtime show significantly higher attrition rates.
- Frequent business travel is associated with increased attrition risk.
- Certain job roles exhibit disproportionately high attrition and may require targeted retention strategies.
- Sensitive attributes (e.g., gender, marital status) were reviewed for bias detection only and excluded from predictive use.