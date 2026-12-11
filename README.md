# Data Science & Machine Learning Portfolio

A collection of Python data analysis, preprocessing, and predictive modeling scripts covering healthcare, education, credit risk, and retail sales datasets.

##  Repository Contents

### 1. Credit Risk Classification & Model Tuning
* **Focus:** Predicting high-risk loan applicants and evaluating the bias-variance trade-off.
* **Techniques:** 
  * Median/Mode imputation, duplicate removal, and IQR outlier clipping.
  * One-hot encoding for nominal variables and `StandardScaler` normalization.
  * Dimensionality reduction using **Principal Component Analysis (PCA)** (retaining 16/22 features for >90% variance).
  * Model comparison across **Logistic Regression**, **K-Nearest Neighbors (KNN)**, and **Decision Trees**.
  * Hyperparameter tuning (`max_depth=10`, `min_samples_leaf=2`, `entropy`), boosting the Decision Tree F1-score from `0.758` to `0.8125`.

### 2. Retail & Cafe Sales Dashboard (`#6f4e37` Theme)
* **Focus:** Exploratory Data Analysis (EDA) and revenue visualization.
* **Techniques:** Multi-panel `matplotlib` subplot generation (`2x2` grid) analyzing revenue breakdowns by **Item**, **Payment Method**, **Location**, and **Monthly Trends**.

### 3. WHO Life Expectancy Analysis (`Life Expectancy Data.csv`)
* **Focus:** Data cleaning and statistical distribution profiling.
* **Techniques:** Automated column header whitespace sanitization, missing value reporting (`missing_pct`), and univariate outlier detection via `seaborn` boxplots.

### 4. Student Performance & HR Analytics (`Student_Performance.csv`)
* **Focus:** Data ingestion and grouped descriptive statistics.
* **Techniques:** Group-level aggregations (mean, standard deviation) and Coefficient of Variation (`CV`) calculations across organizational departments.

---

##  Tech Stack & Libraries
* **Language:** Python 3.x
* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Machine Learning:** `scikit-learn` (`train_test_split`, `StandardScaler`, `PCA`, `DecisionTreeClassifier`, `KNeighborsClassifier`, `LogisticRegression`)

##  How to Run
1. Clone this repository to your local machine:
   ```bash
   git clone <your-repository-url>
   ```
2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Ensure the corresponding `.csv` datasets are placed in the root directory (or update the file paths in `pd.read_csv()`), then run the Jupyter Notebooks (`.ipynb`) or Python scripts (`.py`).

