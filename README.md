# 📱 Mobile Phone Price Range Prediction

## 📌 Project Overview

This project focuses on analyzing mobile phone specifications and predicting their price ranges using Machine Learning classification algorithms.

The objective is to build a predictive model that classifies mobile phones into four price categories based on their hardware specifications and features, helping businesses understand the factors influencing mobile phone pricing.

## 🎯 Business Objectives

- Perform Exploratory Data Analysis (EDA) to understand mobile phone specifications.
- Identify important features influencing mobile phone price ranges.
- Build and evaluate multiple Machine Learning classification models.
- Predict mobile phone price categories based on product specifications.
- Generate insights that can support pricing strategies and business decisions.

## 📂 Dataset Description

The dataset contains **2,000 records and 21 columns**, including 20 independent variables and one target variable.

### Target Variable

`price_range`

| Value | Price Category |
|---|---|
| 0 | Low Cost |
| 1 | Medium Cost |
| 2 | High Cost |
| 3 | Very High Cost |

### Features

The dataset includes specifications such as:

- Battery Power
- Bluetooth Availability
- Clock Speed
- Dual SIM Support
- Front Camera
- 3G and 4G Connectivity
- Internal Memory
- Mobile Weight
- Number of Processor Cores
- Primary Camera
- Pixel Resolution
- RAM
- Screen Dimensions
- Talk Time
- Touch Screen
- Wi-Fi Availability

## 🛠️ Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 🔍 Project Workflow

### 1. Data Understanding & Preprocessing

- Loaded and inspected the dataset.
- Examined dataset dimensions, column names, and data types.
- Generated descriptive statistical summaries.
- Checked for missing values and duplicate records.
- Confirmed that all features were numerical.
- No missing values or duplicate records were identified.

### 2. Exploratory Data Analysis (EDA)

Performed three levels of data analysis:

**Univariate Analysis**
- Analyzed price range distribution.
- Examined individual feature distributions.
- Studied RAM, battery power, and internal memory.

**Bivariate Analysis**
- Investigated the relationship between RAM and price range.
- Compared battery power across price categories.
- Analyzed internal memory against mobile phone prices.

**Multivariate Analysis**
- Created pair plots to understand feature relationships.
- Generated a correlation heatmap.
- Examined relationships between mobile specifications and price range.

### 3. Key EDA Insights

- The target variable is evenly distributed across the four price categories.
- RAM shows a strong positive relationship with mobile phone price range.
- Battery power has a moderate influence on price.
- Display resolution features also contribute to price prediction.
- Features such as mobile weight and mobile depth show relatively weak correlations.

### 4. Feature Engineering & Preprocessing

- Separated independent variables (X) and the target variable (y).
- Split the dataset into training and testing sets.
- Used an 80:20 train-test split.
- Applied StandardScaler for feature scaling.
- Implemented Scikit-learn pipelines for preprocessing and model training.

### 5. Machine Learning Models

The following classification algorithms were implemented and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree Classifier
4. Random Forest Classifier

Hyperparameter tuning was also performed using GridSearchCV for the Random Forest model.

## 📊 Model Performance Comparison

The following results were obtained using the test dataset:

| Algorithm | Accuracy |
|---|---:|
| Logistic Regression | 97.50% |
| Random Forest | 90.00% |
| Decision Tree | 82.50% |
| K-Nearest Neighbors | 53.00% |

<ins>Best Performing Model: Logistic Regression</ins>

Logistic Regression achieved the highest test accuracy of **97.50%**, outperforming the other evaluated classification algorithms.

### Random Forest Hyperparameter Tuning

GridSearchCV was used to identify the best Random Forest parameters.

Best parameters:

- `n_estimators`: 200
- `max_depth`: 20
- `min_samples_split`: 5

The tuned Random Forest model achieved an accuracy of **88.25%** on the test dataset.

## 💡 Business Insights & Applications

This Machine Learning project can help mobile phone businesses in several ways:

- **Pricing Strategy:** Understand how hardware specifications influence mobile phone price categories.
- **Product Positioning:** Identify suitable price segments based on product specifications.
- **Market Analysis:** Understand the relationship between mobile features and pricing.
- **Decision Support:** Support data-driven decisions when planning new mobile phone models.
- **Competitive Advantage:** Use predictive insights to develop products aligned with target price segments.

## 🏆 Conclusion

The project demonstrates how Machine Learning can be used to predict mobile phone price categories based on hardware specifications.

Among the four evaluated classification algorithms, Logistic Regression achieved the best performance with **97.50% accuracy**.

The analysis also identified RAM as an important feature associated with mobile phone pricing.

Overall, this project demonstrates the practical application of data analysis, visualization, preprocessing, and supervised Machine Learning in solving a business-oriented classification problem.

## 🚀 How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/your-username/Cellphone-Price-Prediction.git
```

**2. Navigate to the project directory**

```bash
cd Cellphone-Price-Prediction
```

**3. Install the required libraries**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

**4. Add the dataset**

Place `Cellphone.csv` in the project directory.

**5. Run the notebook**

Open `Cellphone_prediction.ipynb` using Jupyter Notebook or Google Colab and execute the cells.

## 📁 Project Structure

```text
Cellphone-Price-Prediction/
│
├── Cellphone_prediction.ipynb
├── Cellphone.csv
└── README.md
```

## 👩‍💻 Author

**Harini Alaguraj**

Aspiring Data Analyst | Python | SQL | Machine Learning | Data Visualization

---

⭐ If you find this project interesting, feel free to star the repository!
