# Titanic Survival Prediction: Data Analysis and Feature Engineering

This notebook performs an exploratory data analysis (EDA) and feature engineering on the classic Titanic dataset to uncover factors influencing passenger survival.

## Table of Contents
1.  **Importing Libraries**
2.  **Data Loading and Preprocessing**
3.  **Data Cleaning**
4.  **Data Analysis**
    *   Univariate Analysis
    *   Bivariate Analysis
    *   Multivariate Analysis
5.  **Feature Engineering**
6.  **Correlation Analysis**

## 1. Importing Libraries
Relevant Python libraries such as `pandas` for data manipulation, `numpy` for numerical operations, `matplotlib` for plotting, and `seaborn` for statistical visualizations are imported.

## 2. Data Loading and Preprocessing
The `Titanic-Dataset.csv` file is loaded into a pandas DataFrame. Initial checks (`.head()`, `.sample()`, `.info()`, `.describe()`) are performed to understand the data structure, identify missing values, and get statistical summaries.

## 3. Data Cleaning
Missing values in the `Age` column are imputed with the median age, and missing `Embarked` values are filled with the mode. The `Cabin` column, which had a significant number of missing values, is transformed into a `Has_Cabin` binary feature (1 if cabin info is present, 0 otherwise) and the original `Cabin` column is then dropped.

## 4. Data Analysis
### Univariate Analysis
Distributions of individual features (`Survived`, `Pclass`, `Sex`, `Embarked`, `SibSp`, `Parch`, `Age`, `Fare`) are visualized using count plots and histograms to understand their patterns.

**Key Insights (Categorical):**
*   Most passengers did not survive.
*   The 3rd class was the most populated.
*   Significantly more males than females.
*   Most passengers embarked from Southampton ('S').
*   Most passengers traveled alone.

**Key Insights (Numerical):**
*   Age distribution peaks around 20-30 years.
*   Fare distribution is heavily right-skewed, with most tickets being cheap.

### Bivariate Analysis
Survival rates are examined against various features to identify potential predictors.

**Key Insights:**
*   **Pclass:** 1st class passengers had a significantly higher survival rate than 3rd class.
*   **Sex:** Females had a much higher survival rate (~75%) than males (below 20%).
*   **Embarked:** Passengers from Cherbourg ('C') had higher survival rates.
*   **Has_Cabin:** Passengers with cabin information had higher survival rates.
*   **AgeGroup:** Children (0-12) had high survival rates, young adults (18-35) had lower survival rates, and seniors (60-80) also had low survival rates.

### Multivariate Analysis
Interactions between multiple features and survival are explored.

**Key Insights:**
*   **Pclass and Sex:** Females in all classes had significantly higher survival rates than males.
*   **Embarked and Sex:** Females had consistently higher survival rates across all ports. Cherbourg (C) had the highest overall survival rates.
*   **Age Distribution by Sex and Survival:** Violin plots show distinct age distributions for survival across genders.

## 5. Feature Engineering
New features are created to potentially improve model performance:
*   **`FamilySize`**: Sum of `SibSp`, `Parch`, and 1 (for the passenger).
*   **`IsAlone`**: Binary feature indicating if a passenger traveled alone.
*   **`Title`**: Extracted from the `Name` column and categorized (e.g., 'Mr', 'Miss', 'Mrs', 'Master', 'Rare').

**Key Insights (Engineered Features):**
*   Passengers traveling alone had lower survival rates.
*   Small families (2-4 members) had the highest survival rates.
*   Titles like 'Miss' and 'Mrs' (often associated with females and children) had higher survival rates than 'Mr'.

## 6. Correlation Analysis
A correlation heatmap of numerical features is generated to understand the relationships between variables, including the engineered features, and their correlation with survival.
