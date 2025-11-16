# 🛳️ Titanic Dataset – Exploratory Data Analysis (EDA)
This project performs a complete Exploratory Data Analysis (EDA) on the classic Titanic dataset, uncovering insights about passenger demographics, survival trends, and data quality.<br><br>
The goal is to understand the structure of the data, clean it, visualize patterns, and extract meaningful conclusions.

## 📌 Project Overview
In this EDA, I:
- Loaded & inspected the Titanic dataset
- Identified missing values using visualizations
- Cleaned the dataset (Age, Cabin, Embarked handling)
- Analyzed survival patterns across gender, passenger class, age, and more
- Created insightful visualizations using Pandas, Seaborn, and Matplotlib
## 🧹 Data Cleaning Steps
### ✔ Missing Values
- Age: Filled using group-wise mean (by Pclass & Sex)
- Embarked: Filled using mode (S)
- Cabin: Dropped (77% missing → not useful)
### ✔ Data Types
Ensured all numerical/categorical columns were correctly typed
- ✔ Removed unnecessary columns
- Dropped columns that do not aid EDA or modeling
#### 📊 Visualizations Included
- Heatmap of missing values
- Countplots of survival by:
    - Gender
    - Passenger Class
- Age distribution (histogram)
- Boxplots of Age by Pclass
- Group-wise survival insights
## 🔍 Key Insights
- 1️⃣ Gender & Survival
Females survived at a much higher rate than males
"Women and children first" policy is strongly reflected
- 2️⃣ Passenger Class
3rd class passengers had the highest mortality rate
1st class passengers survived more, likely due to better access to lifeboats
- 3️⃣ Age Distribution
Younger passengers were more common
Some survival bias exists by age groups
- 4️⃣ Embarked Patterns
Majority boarded at Southampton (‘S’)
## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
## 🚀 How to Run
- First run:

        pip install pandas numpy matplotlib seaborn

- Then run:   
    
        jupyter notebook TitanicEDA.ipynb

## Thank You For reading