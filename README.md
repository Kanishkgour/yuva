# yuva
# Week 1: Explore a Dataset (Exploratory Data Analysis)

## Overview
This repository contains the Google Colab notebook (`.ipynb`) for **Week 1: Explore a Dataset**, focusing on loading, inspecting, and visualizing the Titanic dataset using `pandas`, `matplotlib`, and `seaborn`.

## Objectives Covered
1. **Machine Learning Fundamentals:** Summary of supervised vs. unsupervised learning with real-world examples.
2. **Data Inspection (`pandas`):** Checked dataset shape `(891, 12)`, column data types, missing values, and descriptive statistics.
3. **Data Visualization (`matplotlib` & `seaborn`):**
   - **Histogram:** Distribution of passenger age.
   - **Count Plot:** Survival counts across passenger classes (`Pclass`).
   - **Boxplot:** Ticket fare distribution segmented by survival status.
   - **Correlation Heatmap:** Pairwise correlations among numerical features.

## Files
- `Week1_Explore_Dataset.ipynb` — Complete executable Jupyter/Colab notebook with outputs.# Week 1: Explore a Dataset (Exploratory Data Analysis)

## Overview
This repository contains the Google Colab notebook (`.ipynb`) for **Week 1: Explore a Dataset**, focusing on loading, inspecting, and visualizing the Titanic dataset using `pandas`, `matplotlib`, and `seaborn`.

## Objectives Covered
1. **Machine Learning Fundamentals:** Summary of supervised vs. unsupervised learning with real-world examples.
2. **Data Inspection (`pandas`):** Checked dataset shape `(891, 12)`, column data types, missing values, and descriptive statistics.
3. **Data Visualization (`matplotlib` & `seaborn`):**
   - **Histogram:** Distribution of passenger age.
   - **Count Plot:** Survival counts across passenger classes (`Pclass`).
   - **Boxplot:** Ticket fare distribution segmented by survival status.
   - **Correlation Heatmap:** Pairwise correlations among numerical features.

## Files
- `Week1_Explore_Dataset.ipynb` — Complete executable Jupyter/Colab notebook with outputs.




## Week 2: Prepare the Data

### Overview
This project covers data preprocessing using the Titanic dataset with Python and Scikit-learn.

### Objectives Completed

1. **Missing Value Handling**
   - Filled missing Age values using median.
   - Filled missing Embarked values using mode.
   - Excluded the Cabin column due to extensive missing data.

2. **Categorical Encoding**
   - Applied one-hot encoding to Sex and Embarked.
   - Converted categorical information into numerical features.

3. **Feature Scaling**
   - Applied StandardScaler to Age and Fare.
   - Fitted the scaler using training data only.

4. **Train-Test Split**
   - Divided the dataset into 80% training and 20% testing data.
   - Used stratified splitting.

5. **Feature Importance**
   - Used Random Forest Classifier.
   - Identified the top five important features.
   - Visualized feature importance using a bar chart.

### Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

### Notebook
`Week2_Prepare_the_Data.ipynb`

### Dataset
Titanic Dataset: https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
