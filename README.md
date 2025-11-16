# AI & ML Internship – Task 1  
## Data Cleaning & Preprocessing – Titanic Dataset

This project is part of the **Elevate Labs AI & ML Internship**.  
Task 1 focuses on **data cleaning, handling missing values, encoding, feature scaling, and outlier detection** using the Titanic dataset.

---

## 📌 Objectives
- Import and explore the dataset  
- Handle missing data  
- Encode categorical variables  
- Detect and remove outliers  
- Scale numerical features  
- Save the cleaned dataset  

---

## 🛠️ Tools Used
- Python  
- Jupyter Notebook  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 📊 Steps Performed

### 1. Load and inspect dataset  
Checked:
- shape  
- data types  
- missing values  
- statistical summary  

### 2. Missing value handling  
- Filled `Age` and `Fare` using median  
- Filled `Embarked` using mode  
- Dropped `Cabin` due to many missing entries  

### 3. Categorical Encoding  
- `Sex` → Label Encoding (0/1)  
- `Embarked` → One-Hot Encoding  

### 4. Outlier Detection  
Used boxplots for `Age` and `Fare`.

### 5. Outlier Removal  
Applied the **IQR method** for:
- Age  
- Fare  

### 6. Feature Scaling  
Standardized:
- Age  
- Fare  
- Pclass  
- SibSp  
- Parch  

### 7. Saved Cleaned Dataset  
Saved at:  
`outputs/cleaned_titanic.csv`

# 🚢 Task 2 – Exploratory Data Analysis (EDA)

This task focuses on performing Exploratory Data Analysis on the Titanic dataset to understand patterns, distributions, correlations, and data structure before modeling.

---

## 📌 Steps Performed
- Imported data and inspected basic structure
- Generated summary statistics (numerical & categorical)
- Checked missing values
- Plotted histograms for distributions
- Used boxplots to detect outliers
- Created countplots for categorical features
- Computed correlation matrix & heatmap
- Generated pairplot for feature relationships
- Wrote insights based on visual analysis

---

## 📊 Key Insights
- **Fare** is highly right-skewed; contains outliers  
- **Age** has a few outliers  
- More **males** than females on the ship  
- Most passengers belonged to **3rd class**  
- Higher survival rates for **females** and **1st class** passengers  
- **Pclass** and **Fare** show strong negative correlation  

---

## 🛠 Tools Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

---

## 📁 Files Included
- `notebooks/Task2_EDA.ipynb`
- `data/titanic.csv`

---

## ✨ Author
Moha Varshini – Elevate Labs ML Internship

