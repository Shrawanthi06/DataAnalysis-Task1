# Breast Cancer Data Cleaning and Visualization

## 📌 Dataset
- **Source**: Kaggle - Breast Cancer Dataset

## ✅ Tasks Performed
1. **Exploration** using:
   - `df.head()` to view first 5 rows
   - `df.describe()` for summary statistics
   - `df.info()` to inspect data types

2. **Missing Values**:
   - Used `df.isna().sum()` to detect nulls
   - Applied `.replace()` to fill or clean entries

3. **Data Cleaning**:
   - Standardized column names (lowercase, underscores)
   - Converted data types where needed

4. **Visualizations**:
   - **Heatmap** for correlation matrix
   - **Bar charts** to explore class distribution, feature patterns

5. **Export**:
   - Cleaned dataset saved as `breast_cancer_cleaned.csv`

## 📊 Insights
- The dataset had no major missing values.
- Correlations between radius and perimeter were strong.
- Malignant and benign classes are imbalanced.

## 📎 Files Included
- `preprocessing_script.ipynb`: All data cleaning and visuals
- `breast_cancer_cleaned.csv`: Final cleaned data
- `plots/`: Contains all visualizations
# DataAnalysis-Task1
