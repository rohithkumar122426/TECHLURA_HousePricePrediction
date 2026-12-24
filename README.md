# TECHLURA_HousePricePrediction

## 1. Project Overview
This project develops a Machine Learning model to predict house sale prices using property features such as living area, number of bedrooms, bathrooms and other characteristics.

## 2. Objective
To build and compare regression models and predict house prices using historical housing data.

## 3. Dataset
- Dataset: House Prices
- Source: OpenML
- Total records: 1460
- Input features: 80
- Target variable: SalePrice

## 4. Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 5. Methodology
1. Import required libraries.
2. Load the housing dataset.
3. Explore and clean the data.
4. Visualize house price distributions.
5. Split the dataset into training and testing data.
6. Handle missing values and encode categorical features.
7. Train Linear Regression.
8. Train Random Forest Regression.
9. Evaluate both models.
10. Perform sample predictions and error analysis.

## 6. Model Evaluation Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 20461.90 | 31061.81 | 0.8742 |
| Random Forest | 17745.93 | 29319.41 | 0.8879 |

## 7. Conclusion
Random Forest Regression performed better than Linear Regression on the test dataset, achieving a higher R² score and lower prediction errors.

## 8. Limitations
- Prediction accuracy depends on dataset quality.
- Some expensive houses have larger prediction errors.
- Missing or unusual property details may affect predictions.
- The model uses historical housing data.
- Actual market prices may change over time.

## 9. How to Run
Open the `House_Price_Prediction.ipynb` notebook using Google Colab and run the cells in order.
