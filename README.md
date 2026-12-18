# Used-Car-Resale-Price-Prediction
## Project Overview
This project focuses on analyzing used car data and predicting resale prices using Python and Machine Learning techniques. The main objective is to understand how different factors, such as car age, kilometers driven, engine capacity, mileage, fuel type, and showroom price, influence the resale value of a vehicle.

The project involves data preprocessing, exploratory data analysis (EDA), data visualization, and the implementation of multiple regression models to identify an effective approach for predicting used car resale prices.

## Objectives
- Clean and preprocess the dataset by handling missing values, special values, and duplicate records.
- Identify and treat outliers using the Interquartile Range (IQR) method.
- Perform exploratory data analysis to understand patterns and relationships within the dataset.
- Visualize the relationship between car features and resale prices.
- Build and compare different machine learning regression models.
- Evaluate model performance using appropriate evaluation metrics.

## Tools and Technologies
- **Python** – Programming language
- **Pandas & NumPy** – Data manipulation and preprocessing
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine learning and model evaluation
- **Google Colab / Jupyter Notebook** – Development environment

## Project Workflow

1. **Data Loading:** Imported the used car dataset containing 2,000 records and 8 columns.
2. **Data Cleaning:** Identified missing values, replaced special values (-999) with NaN, handled missing data using median and mode imputation, and removed duplicate records.
3. **Outlier Treatment:** Detected and handled outliers using the IQR method.
4. **Exploratory Data Analysis:** Analyzed resale price distribution and examined correlations between numerical variables.
5. **Data Visualization:** Created histograms, correlation heatmaps, regression plots, and bar charts to understand important relationships.
6. **Model Building:** Developed and compared three regression models:
   - Linear Regression
   - Ridge Regression
   - Random Forest Regressor
7. **Model Evaluation:** Evaluated model performance using R² Score, Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE).

## Machine Learning Models
The following models were implemented to predict used car resale prices:

- Linear Regression
- Ridge Regression
- Random Forest Regression

The models were trained using an 80:20 train-test split and evaluated to compare their predictive performance.

## Evaluation Metrics
- **R² Score:** Measures how well the model explains variations in resale prices.
- **MAE:** Measures the average absolute difference between actual and predicted prices.
- **RMSE:** Measures prediction errors while giving greater weight to larger errors.

## Key Outcome
The project demonstrates how data analysis and machine learning can be applied to understand the factors influencing used car resale prices and develop predictive models. Comparing different regression techniques helps evaluate their effectiveness in estimating vehicle resale values.

## Conclusion
This project provided practical experience in the complete machine learning workflow, from data preprocessing and visualization to regression modelling and performance evaluation. It highlights the importance of data quality, feature analysis, and model comparison in developing reliable price prediction solutions.

---
**Project Type:** Data Analytics | Machine Learning | Regression Analysis

**Author:** Srija Saha
